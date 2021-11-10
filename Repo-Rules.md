## Branch

## Commit

## Pull Request

## Review

## Pipeline tests

### Lecture notes:
- Editor level (look up VSCode extensions), install shared preferences
- Pipeline
    - a) Repo main branch push -> deploy destination (external e.g. Heroku, notify)
    - b) Branches + Merging -> Pull requests, different branches for dev (stage) vs deploy (main)
    - c) Issues (commit messages, standardized format) -> releases and change logs, build change logs automatically upon commit messages
    - d) Version num senver - 1.0.3 etc., date + release concept: 091121 - buildver (good for CR)

- Do pipeline first then app second
    - e) content pieces - HTML, CSS, JavaScript, JSON, images (media), JavaScript, PHP -> make sure each of these pieces are quality before putting together
        - HTML: validation, formatting, linting, optimization (minification removes whitespace, comments) ==> /dist
        - CSS: transform (sccs, sas), formatting, linting, validation, optimization
        - JS: transform (TypeScript, ES5 vs ES6), format, lint, validate, optimize, **UNIT TESTING**, complexity check (score output ABC)
        - Media: image format, image size, optimization (compression - should you be doing this?)
    - f) 
