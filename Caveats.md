List of caveats when doing SSR:
- Importing svg file will cause runtime error on development (svg import didn't re-hydrate properly), but the errors are gone after production build