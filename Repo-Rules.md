## Branch

## Commit

## Pull Request

## Review

## Pipeline tests

### Lecture notes (11/09/21):
- Editor level (look up VSCode extensions), install shared preferences
- Pipeline
    - a) Repo main branch push -> deploy destination (external e.g. Heroku, notify)
    - b) Branches + Merging -> Pull requests, different branches for dev (stage) vs deploy (main)
    - c) Issues (commit messages, standardized format) -> releases and change logs, build change logs automatically upon commit messages
    - d) Version num senver - 1.0.3 etc., date + release concept: 091121 - buildver (good for CR)

- Do pipeline first then app second
    - content pieces - HTML, CSS, JavaScript, JSON, images (media), JavaScript, PHP -> make sure each of these pieces are quality before putting together
        - e) HTML: validation, formatting, linting, optimization (minification removes whitespace, comments) ==> /dist
        - f) CSS: transform (sccs, sas), formatting, linting, validation, optimization
        - g) Media: image format, image size, optimization (compression - should you be doing this? tools to auto-optimize images)
        - h) JS: transform (TypeScript, ES5 vs ES6), format, lint, validate, optimize, **UNIT TESTING**, complexity check (score output ABC)
    - i) Assemble: DOM automation, pixel testing, accessibility checking, speed checking, human validation, deploy live
    - DocGen - auto documentation generation for JS... could generate documents for all of files

- App
    - a) Stub the flow & the files
        - Think about what your URL paths are going to be, map to specific JS files (stub files out)
        - Put a comment at the top saying this is a file for X
    - b) Stub the components
        - Can build out the components in the same incremental fashion
    - c) Click and see interface (maybe with hard-coded data) - looks like rough wireframe ==> can shape down Pipeline i)
    - d) Implement incrementally by feature importance - think about data layer and component layer
        - Will take some days to get to d)

- Playstyle: mob --> pair --> solo
    - Mob: all coming together to flesh out code - quick win is to find a time to get together for 1 hour, all work together on the same time on the same thing
        - Hopefully everyone is learning the style, going to get tedious but everyone will know what's going on
        - Going to require that you have team agreement on this stuff (e.g. linting, styling)
    - Pair: working on a feature together - suggested to do pair programming
