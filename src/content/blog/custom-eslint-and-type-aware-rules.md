---
title: "Custom ESLint and type-aware rules"
date: 2027-01-06
tags:
  - eslint
  - typescript
  - frontend
---

ESLint rules do not mutate the Abstract Syntax Tree (AST) in place during traversal. Because ESLint runs all configured rules against a single shared AST (and ASTs omit formatting details like whitespace and comments), mutating nodes directly would break other rules running in the same pass and corrupt the original code style. Instead, rules inspect AST nodes and use ESLint's `fixer` API to propose text-based edits using character ranges. This design allows ESLint to detect conflicting fixes, preserve formatting and comments, and safely re-parse the updated source code on subsequent passes until no more fixes apply.

This post covers building custom ESLint rules in TypeScript, including basic syntax-only autofixers and suggestions, as well as advanced type-aware rules using `@typescript-eslint/utils` and the TypeScript `TypeChecker`.

## Prerequisites and rule types

### Installation

Install ESLint, TypeScript, the `typescript-eslint` tooling, and Vitest:

```bash
npm install --save-dev eslint typescript @types/estree typescript-eslint @typescript-eslint/utils @typescript-eslint/rule-tester vitest
```

### ESLint rule categories

Every custom rule declares a `meta.type` property describing its purpose:

| Rule type | Purpose | Typical use case |
| ----- | ----- | ----- |
| `problem` | Identifies code that causes an error or confusing behavior. | Disallowing unsafe `eval()` calls or unreachable code. |
| `suggestion` | Identifies a better way to write code without changing whether it runs. | Preferring `const` over `let` or replacing deprecated helper functions. |
| `layout` | Enforces code appearance rather than execution behavior. | Requiring trailing commas, specific spacing, or semicolons. |

## Basic AST rules: autofixers vs. suggestions

### Autofixer rule

Use an autofixer when the transformation is safe and preserves runtime behavior. Set `meta.fixable` to `"code"` (logic/syntax changes) or `"whitespace"` (formatting changes), and return a fix operation from `fix(fixer)`.

This `layout` rule removes spaces and tabs before the semicolon of a variable declaration. It skips declarations with comments or line breaks between the preceding token and the semicolon.

**`rules/no-space-before-declaration-semicolon.ts`**

```ts
import type { Rule } from "eslint";

export const noSpaceBeforeDeclarationSemicolon: Rule.RuleModule = {
  meta: {
    type: "layout",
    fixable: "whitespace",
    schema: [],
    messages: {
      unexpectedSpace: "Remove whitespace before the semicolon.",
    },
  },

  create(context) {
    const sourceCode = context.sourceCode;

    return {
      VariableDeclaration(node) {
        const semicolon = sourceCode.getLastToken(node);
        if (!semicolon || semicolon.value !== ";") {
          return;
        }

        const previousToken = sourceCode.getTokenBefore(semicolon);
        if (!previousToken) {
          return;
        }

        const start = previousToken.range[1];
        const end = semicolon.range[0];
        if (!/^[ \t]+$/.test(sourceCode.text.slice(start, end))) {
          return;
        }

        context.report({
          node,
          messageId: "unexpectedSpace",
          fix(fixer) {
            return fixer.removeRange([start, end]);
          },
        });
      },
    };
  },
};
```

For example, `const answer = 42  ;` becomes `const answer = 42;`. After registering the rule in the configuration below, run:

```bash
npx eslint --fix .
```

### Suggestion-only rule

Use a suggestion-only rule when a fix might alter runtime behavior or requires developer judgment. Set `meta.hasSuggestions` to `true`, omit `meta.fixable`, and provide a `suggest` array inside `context.report()`. ESLint does not apply suggestions during `eslint --fix`; editors surface them in the quick-fix menu instead.

This rule handles direct `console.log()` calls written with dot notation. It excludes computed access such as `console[log]()` because `log` there is an expression whose value selects the property; renaming it to `debug` would change that expression rather than target the `console.log` property. The removal suggestion is offered only when the call is a standalone expression statement.

**`rules/prefer-structured-log.ts`**

```ts
import type { Rule } from "eslint";

export const preferStructuredLog: Rule.RuleModule = {
  meta: {
    type: "suggestion",
    docs: {
      description: "Suggest replacing or removing console.log() calls.",
    },
    hasSuggestions: true,
    schema: [],
    messages: {
      avoidLog: "Avoid console.log() in production code.",
      useDebug: "Replace console.log() with console.debug().",
      removeLog: "Remove this console.log() statement.",
    },
  },

  create(context) {
    return {
      CallExpression(node) {
        const { callee } = node;
        if (
          callee.type === "MemberExpression" &&
          !callee.computed &&
          callee.object.type === "Identifier" &&
          callee.object.name === "console" &&
          callee.property.type === "Identifier" &&
          callee.property.name === "log"
        ) {
          const statement = node.parent;
          context.report({
            node,
            messageId: "avoidLog",
            suggest: [
              {
                messageId: "useDebug",
                fix(fixer) {
                  return fixer.replaceText(callee.property, "debug");
                },
              },
              ...(statement?.type === "ExpressionStatement"
                ? [
                    {
                      messageId: "removeLog",
                      fix(fixer: Rule.RuleFixer) {
                        return fixer.replaceText(statement, ";");
                      },
                    },
                  ]
                : []),
            ],
          });
        }
      },
    };
  },
};

```

## Configuration, severity, and aborting execution

### Registering a plugin and setting severity

ESLint supports three severity levels in flat config (`eslint.config.ts`):

* `"off"` or `0`: Disables the rule.
* `"warn"` or `1`: Reports a warning without affecting the exit code.
* `"error"` or `2`: Reports an error and sets the exit code to `1`.

**`eslint.config.ts`**

```ts
import type { Linter } from "eslint";
import tseslint from "typescript-eslint";
import { noSpaceBeforeDeclarationSemicolon } from "./rules/no-space-before-declaration-semicolon";
import { preferStructuredLog } from "./rules/prefer-structured-log";

const customPlugin = {
  rules: {
    "no-space-before-declaration-semicolon": noSpaceBeforeDeclarationSemicolon,
    "prefer-structured-log": preferStructuredLog,
  },
};

const config: Linter.Config[] = [
  {
    files: ["**/*.js", "**/*.jsx", "**/*.ts", "**/*.tsx"],
    languageOptions: {
      parser: tseslint.parser,
    },
    plugins: {
      custom: customPlugin,
    },
    rules: {
      "custom/no-space-before-declaration-semicolon": "error",
      "custom/prefer-structured-log": "warn",
    },
  },
];

export default config;

```

### Aborting tests and CI pipelines

* **Fail CI on errors and warnings:** ESLint exits with code `1` whenever an `"error"` rule reports a violation. Pass `--max-warnings=0` to treat warnings as fatal as well. Chain ESLint before your tests using `&&`:

  ```json
  {
    "scripts": {
      "test": "eslint . --max-warnings=0 && vitest run"
    }
  }

  ```

* **Abort rule unit tests immediately:** Pass the bail flag to your test runner so it stops on the first `RuleTester` `AssertionError`:

  ```bash
  npx vitest run --bail 1
  # or
  npx jest --bail

  ```

* **Hard-abort ESLint mid-run:** ESLint intentionally finishes scanning all files before exiting with code `1`. Throwing an unhandled exception inside a rule visitor terminates ESLint immediately with exit code `2` (fatal error). Use this only for invalid configuration or broken internal invariants, not for normal lint violations.

## Type-aware rules and configurable options

Type-aware rules use `@typescript-eslint/utils` to bridge ESTree AST nodes to the TypeScript compiler's `TypeChecker`.

* **`ESLintUtils.RuleCreator<Options, MessageIds>`** enforces type safety for rule options (always a tuple) and message IDs.

* **`ESLintUtils.getParserServices(context)`** retrieves `services.getTypeAtLocation(node)` and `services.program.getTypeChecker()`. It throws a clear configuration error if typed linting is not enabled.
* **`meta.schema`** validates user options at runtime using JSON Schema Draft 4. Always set `additionalProperties: false` on object schemas so typos fail loudly instead of being ignored.
* **`defaultOptions`** automatically deep-merges with user options and is passed as the second argument to `create(context, [options])`.

### Example: type-aware rule with options and suggestions

This rule flags `Array.prototype.sort()` calls on `number[]` arrays when no comparator is provided, with configurable sort direction and small-array exemptions.

The `https://example.com/eslint-rules/` URL in this and later examples is a placeholder. Replace it with the URL for your rules' documentation.

**`rules/require-number-sort-comparator.ts`**

```ts
import { AST_NODE_TYPES, ESLintUtils } from "@typescript-eslint/utils";
import ts from "typescript";

export type Options = [
  {
    direction?: "ascending" | "descending";
    ignoreSmallArrays?: boolean;
  },
];

export type MessageIds =
  | "missingComparator"
  | "addAscendingComparator"
  | "addDescendingComparator";

const createRule = ESLintUtils.RuleCreator(
  (name) => `https://example.com/eslint-rules/${name}`
);

export const requireNumberSortComparator = createRule<Options, MessageIds>({
  name: "require-number-sort-comparator",
  meta: {
    type: "problem",
    docs: {
      description:
        "Require a comparator function when calling .sort() on number arrays.",
    },
    hasSuggestions: true,
    schema: [
      {
        type: "object",
        properties: {
          direction: {
            type: "string",
            enum: ["ascending", "descending"],
            description: "Default sort direction for the suggested comparator.",
          },
          ignoreSmallArrays: {
            type: "boolean",
            description: "Ignore array literals with fewer than two elements.",
          },
        },
        additionalProperties: false,
      },
    ],
    messages: {
      missingComparator:
        "Calling .sort() on a number array without a comparator sorts values as strings.",
      addAscendingComparator:
        "Add ascending numeric comparator (a, b) => a - b.",
      addDescendingComparator:
        "Add descending numeric comparator (a, b) => b - a.",
    },
  },
  defaultOptions: [
    {
      direction: "ascending",
      ignoreSmallArrays: false,
    },
  ],

  create(context, [options]) {
    const services = ESLintUtils.getParserServices(context);
    const checker = services.program.getTypeChecker();

    return {
      CallExpression(node) {
        if (
          node.arguments.length > 0 ||
          node.callee.type !== AST_NODE_TYPES.MemberExpression ||
          node.callee.property.type !== AST_NODE_TYPES.Identifier ||
          node.callee.property.name !== "sort"
        ) {
          return;
        }

        if (
          options.ignoreSmallArrays &&
          node.callee.object.type === AST_NODE_TYPES.ArrayExpression &&
          node.callee.object.elements.length < 2
        ) {
          return;
        }

        const objectType = services.getTypeAtLocation(node.callee.object);
        if (!checker.isArrayType(objectType)) {
          return;
        }

        const [elementType] = checker.getTypeArguments(
          objectType as ts.TypeReference
        );
        if (
          !elementType ||
          (elementType.flags & ts.TypeFlags.NumberLike) === 0
        ) {
          return;
        }

        const isDescending = options.direction === "descending";

        context.report({
          node,
          messageId: "missingComparator",
          suggest: [
            {
              messageId: isDescending
                ? "addDescendingComparator"
                : "addAscendingComparator",
              fix(fixer) {
                const openParen = context.sourceCode.getTokenAfter(
                  node.typeArguments ?? node.callee,
                  { filter: (token) => token.value === "(" }
                );
                if (!openParen) {
                  return null;
                }
                const comparator = isDescending
                  ? "(a, b) => b - a"
                  : "(a, b) => a - b";
                return fixer.insertTextAfter(openParen, comparator);
              },
            },
          ],
        });
      },
    };
  },
});

```

### Enabling typed linting in flat config

Enable `parserOptions.projectService: true` and pass rule options as an array starting with the severity:

```ts
import tseslint from "typescript-eslint";
import { requireNumberSortComparator } from "./rules/require-number-sort-comparator";

export default tseslint.config({
  files: ["**/*.js", "**/*.jsx", "**/*.ts", "**/*.tsx"],
  languageOptions: {
    parser: tseslint.parser,
    parserOptions: {
      projectService: true,
      tsconfigRootDir: import.meta.dirname,
    },
  },
  plugins: {
    custom: {
      rules: {
        "require-number-sort-comparator": requireNumberSortComparator,
      },
    },
  },
  rules: {
    "custom/require-number-sort-comparator": [
      "error",
      {
        direction: "descending",
        ignoreSmallArrays: true,
      },
    ],
  },
});

```

The `typescript-eslint` parser handles JavaScript and TypeScript files. To include JavaScript files in typed linting, enable JavaScript support in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true
  },
  "include": ["src/**/*"]
}
```

Set `checkJs` to `true` to type-check JavaScript source files. Set `allowJs` to `true` so TypeScript project discovery includes those files.

Align the ESLint `files` globs with the files included in your project's TypeScript configuration. For example, if your `tsconfig.json` includes only `src/**/*`, restrict typed linting to files in `src` or expand the TypeScript configuration to include the other files you want to lint.

## Advanced `ts.TypeChecker` patterns

### Unwrapping generics, unions, and intersections

`services.getTypeAtLocation(node)` may return a generic type parameter (`T extends number[]`), a union (`number[] | string[]`), or an intersection (`number[] & { tag: string }`). Unwrap them recursively while tracking visited types in a `Set` to guard against circular references:

| Type construct | Matching strategy | Example (`isNumberArray`) |
| --- | --- | --- |
| **Generic (`T extends X`)** | Unwrap via `checker.getBaseConstraintOfType(type)`. | `T extends number[]` → inspect `number[]`. |
| **Union (`A \| B`)** | Use `.some()` if *any* branch can trigger the bug. | `number[] \| string[]` → **Flag**. |
| **Intersection (`A & B`)** | Use `.some()` if *any* constituent carries the behavior. | `number[] & { id: string }` → **Flag**. |

```ts
import ts from "typescript";

function isNumberArrayType(
  type: ts.Type,
  checker: ts.TypeChecker,
  visited = new Set<ts.Type>()
): boolean {
  if (visited.has(type)) {
    return false;
  }
  visited.add(type);

  // 1. Unwrap generic type parameters to their constraint
  if ((type.flags & ts.TypeFlags.TypeParameter) !== 0) {
    const constraint = checker.getBaseConstraintOfType(type);
    return constraint ? isNumberArrayType(constraint, checker, visited) : false;
  }

  // 2. Recursively split unions (A | B) and intersections (A & B)
  if (type.isUnionOrIntersection()) {
    return type.types.some((part) =>
      isNumberArrayType(part, checker, visited)
    );
  }

  // 3. Check array and tuple element types
  if (!checker.isArrayType(type) && !checker.isTupleType(type)) {
    return false;
  }

  const typeArgs = checker.getTypeArguments(type as ts.TypeReference);
  return typeArgs.some(
    (arg) =>
      (arg.flags & ts.TypeFlags.NumberLike) !== 0 ||
      (arg.isUnion() &&
        arg.types.some((t) => (t.flags & ts.TypeFlags.NumberLike) !== 0))
  );
}

```

### Unwrapping `Promise` types and `async` returns

Use `checker.getAwaitedType(type)` to match TypeScript's built-in `Awaited<T>` behavior (recursively unwrapping `Promise<T>`, `Promise<Promise<T>>`, and `PromiseLike<T>`, and distributing across unions).

This rule flags `async` functions whose resolved value is `any`:

**`rules/no-async-any-return.ts`**

```ts
import { ESLintUtils, type TSESTree } from "@typescript-eslint/utils";
import ts from "typescript";

type FunctionNode =
  | TSESTree.FunctionDeclaration
  | TSESTree.FunctionExpression
  | TSESTree.ArrowFunctionExpression;

const createRule = ESLintUtils.RuleCreator(
  (name) => `https://example.com/eslint-rules/${name}`
);

export const noAsyncAnyReturn = createRule({
  name: "no-async-any-return",
  meta: {
    type: "problem",
    docs: {
      description:
        "Disallow async functions whose resolved Promise value is any.",
    },
    schema: [],
    messages: {
      asyncAnyReturn:
        "This async function resolves to 'any'. Add an explicit return type or narrow the returned value.",
    },
  },
  defaultOptions: [],

  create(context) {
    const services = ESLintUtils.getParserServices(context);
    const checker = services.program.getTypeChecker();

    function checkAsyncFunction(node: FunctionNode) {
      if (!node.async) {
        return;
      }

      const fnType = services.getTypeAtLocation(node);
      const signatures = checker.getSignaturesOfType(
        fnType,
        ts.SignatureKind.Call
      );

      for (const signature of signatures) {
        const returnType = checker.getReturnTypeOfSignature(signature);
        const awaitedType = checker.getAwaitedType(returnType);

        if (awaitedType && (awaitedType.flags & ts.TypeFlags.Any) !== 0) {
          context.report({
            node: node.returnType ?? node,
            messageId: "asyncAnyReturn",
          });
        }
      }
    }

    return {
      FunctionDeclaration: checkAsyncFunction,
      FunctionExpression: checkAsyncFunction,
      ArrowFunctionExpression: checkAsyncFunction,
    };
  },
});

```

> **Tip:** To also inspect non-`async` functions returning a `Promise`, remove the `if (!node.async)` guard and verify `returnType.getProperty("then")` exists before calling `checker.getAwaitedType(returnType)`.

### Inspecting class methods, getters, and function overloads

Choose between `getSignaturesOfType()` (public call signatures visible to callers) and `getSignatureFromDeclaration()` (the exact signature of a specific AST declaration):

| Construct | ESTree node | TypeChecker method | What it returns |
| ----- | ----- | ----- | ----- |
| **Class method** | `MethodDefinition` (`kind === "method"`) | `getSignatureFromDeclaration(tsNode)` | Method parameters and return type. |
| **Class getter** | `MethodDefinition` (`kind === "get"`) | `getSignatureFromDeclaration(tsNode)` | Zero-parameter signature whose return type is the getter's type. |
| **Overloaded function (public API)** | `FunctionDeclaration` | `getSignaturesOfType(fnType, Call)` | All public overload signatures (excludes implementation signature). |
| **Individual overload** | `TSDeclareFunction` | `getSignatureFromDeclaration(tsNode)` | Exact signature for that single overload declaration. |

In TypeScript 6.0.3, `ts.isSignatureDeclaration` is not a public API, so this example uses declaration-specific guards. TypeScript 7 and later may differ; check the compiler API for the version you use.

**`rules/no-any-public-signature.ts`**

```ts
import { ESLintUtils, type TSESTree } from "@typescript-eslint/utils";
import ts from "typescript";

const createRule = ESLintUtils.RuleCreator(
  (name) => `https://example.com/eslint-rules/${name}`
);

export const noAnyPublicSignature = createRule({
  name: "no-any-public-signature",
  meta: {
    type: "problem",
    docs: {
      description:
        "Disallow 'any' in class method, getter, and function overload signatures.",
    },
    schema: [],
    messages: {
      anyReturn: "Signature return type resolves to 'any'.",
      anyParam: "Parameter '{{name}}' has type 'any'.",
    },
  },
  defaultOptions: [],

  create(context) {
    const services = ESLintUtils.getParserServices(context);
    const checker = services.program.getTypeChecker();

    function checkSignature(
      signature: ts.Signature,
      tsNode: ts.Node,
      reportNode: TSESTree.Node
    ) {
      const returnType = checker.getReturnTypeOfSignature(signature);
      if ((returnType.flags & ts.TypeFlags.Any) !== 0) {
        context.report({ node: reportNode, messageId: "anyReturn" });
      }

      for (const param of signature.getParameters()) {
        const paramType = checker.getTypeOfSymbolAtLocation(param, tsNode);
        if ((paramType.flags & ts.TypeFlags.Any) !== 0) {
          context.report({
            node: reportNode,
            messageId: "anyParam",
            data: { name: param.getName() },
          });
        }
      }
    }

    function inspectDeclaration(
      node: TSESTree.MethodDefinition | TSESTree.TSDeclareFunction
    ) {
      const tsNode = services.esTreeNodeToTSNodeMap.get(node);
      if (
        !ts.isMethodDeclaration(tsNode) &&
        !ts.isGetAccessorDeclaration(tsNode) &&
        !ts.isFunctionDeclaration(tsNode)
      ) {
        return;
      }
      const signature = checker.getSignatureFromDeclaration(tsNode);
      if (signature) {
        checkSignature(signature, tsNode, node);
      }
    }

    return {
      MethodDefinition(node) {
        if (node.kind === "constructor" || node.kind === "set") {
          return;
        }
        inspectDeclaration(node);
      },
      TSDeclareFunction(node) {
        inspectDeclaration(node);
      },
      FunctionDeclaration(node) {
        const tsNode = services.esTreeNodeToTSNodeMap.get(node);
        const hasOverloadDeclarations =
          tsNode.name &&
          checker
            .getSymbolAtLocation(tsNode.name)
            ?.declarations?.some(
              (declaration) =>
                ts.isFunctionDeclaration(declaration) && !declaration.body
            );

        // The TSDeclareFunction visitor already checked bodyless overload declarations
        if (hasOverloadDeclarations) {
          return;
        }

        const fnType = services.getTypeAtLocation(node);
        const signatures = checker.getSignaturesOfType(
          fnType,
          ts.SignatureKind.Call
        );
        for (const signature of signatures) {
          checkSignature(signature, tsNode, node);
        }
      },
    };
  },
});

```

## Unit testing with `@typescript-eslint/rule-tester`

Use `@typescript-eslint/rule-tester` to test type-aware rules with virtual files (no fixture files on disk required).

### Vitest setup (optional)

If using Vitest, bind its lifecycle hooks in a setup file:

```ts
// vitest.setup.ts
import * as vitest from "vitest";
import { RuleTester } from "@typescript-eslint/rule-tester";

RuleTester.afterAll = vitest.afterAll;
RuleTester.it = vitest.it;
RuleTester.itOnly = vitest.it.only;
RuleTester.describe = vitest.describe;
```

Register the setup file in your Vitest configuration so it runs before each test file:

**`vitest.config.ts`**

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    setupFiles: ["./vitest.setup.ts"],
  },
});
```

### Writing test cases

Test valid cases, invalid cases, custom `options`, autofix `output`, and `suggestions`:

**`rules/require-number-sort-comparator.test.ts`**

```ts
import tseslint from "typescript-eslint";
import { RuleTester } from "@typescript-eslint/rule-tester";
import { requireNumberSortComparator } from "./require-number-sort-comparator";

const ruleTester = new RuleTester({
  languageOptions: {
    parser: tseslint.parser,
    parserOptions: {
      projectService: {
        allowDefaultProject: ["*.js", "*.jsx", "*.ts", "*.tsx"],
      },
      tsconfigRootDir: import.meta.dirname,
    },
  },
});

ruleTester.run("require-number-sort-comparator", requireNumberSortComparator, {
  valid: [
    {
      code: `const names = ["charlie", "alice"]; names.sort();`,
    },
    {
      code: `[42].sort();`,
      options: [{ ignoreSmallArrays: true }],
    },
  ],
  invalid: [
    {
      code: `const scores = [10, 2, 30]; scores.sort();`,
      options: [{ direction: "descending" }],
      errors: [
        {
          messageId: "missingComparator",
          suggestions: [
            {
              messageId: "addDescendingComparator",
              output: `const scores = [10, 2, 30]; scores.sort((a, b) => b - a);`,
            },
          ],
        },
      ],
    },
    {
      code: `const scores = [10, 2, 30]; scores.sort?.();`,
      errors: [
        {
          messageId: "missingComparator",
          suggestions: [
            {
              messageId: "addAscendingComparator",
              output: `const scores = [10, 2, 30]; scores.sort?.((a, b) => a - b);`,
            },
          ],
        },
      ],
    },
  ],
});

```

## Performance best practices for large codebases

1. **Filter on the AST first:** Exhaust all cheap syntactic checks before calling `services.getTypeAtLocation()`. Use specific ESQuery selectors to minimize visitor invocations. Return a visitor object like this from your rule's `create` function:

   ```ts
   import type { TSESTree } from "@typescript-eslint/utils";

   const visitors = {
     "CallExpression[arguments.length=0][callee.type='MemberExpression'][callee.property.name='sort']"(
       node: TSESTree.CallExpression
     ) {
       // Only runs on zero-argument .sort() calls
     },
   };
   ```

2. **Avoid expensive TypeChecker APIs:**

   | Avoid | Prefer | Why |
   | ----- | ----- | ----- |
   | `checker.typeToString(type) === "number"` | `(type.flags & ts.TypeFlags.NumberLike) !== 0` | String serialization walks the entire type graph and is brittle. |
   | `checker.getPropertiesOfType(type)` | `type.getProperty("then")` | Enumerating all properties resolves every inherited member on large types. |
   | Repeated `getTypeAtLocation()` in loops | Resolve once and pass `ts.Type` down | Prevents redundant ESTree-to-TSNode map lookups. |

3. **Memoize recursive type checks per file:** Scope a `WeakMap<ts.Type, boolean>` inside `create(context)` so repeated encounters with the same type are cached for the file and garbage-collected automatically afterward.

4. **Optimize configuration and profile timing:**

   * Prefer `parserOptions.projectService: true` over legacy `parserOptions.project`.
   * Restrict type-aware rules to the files that need them, including JavaScript and JSX files when appropriate.
   * Profile rule execution times with:

     ```bash
     TIMING=1 npx eslint .
     ```

## Conclusion

Start with syntax-based rules where possible, and use type-aware rules when the TypeScript compiler provides information your rule needs. Test fixes and suggestions, then apply typed linting selectively to keep it practical for your project.
