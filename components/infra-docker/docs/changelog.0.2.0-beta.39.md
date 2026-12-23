# infra-docker 0.2.0-beta.39

## Fixed
- `writeGeneratedSecretsCompose` in `scripts/e2e-build.ts` only ever read each
  component's root `thonnas-secrets.json`, never `module_path/<module-name>/
  thonnas-secrets.json`. A secret declared only inside an installed module
  (an export or a cross-component import, e.g. a module's optional import of
  another module's generated secret) was correctly discovered, generated and
  stored by `thonnas config resolve`, but no compose variable ever carried it
  into the running container's environment -- a silent gap with no warning
  anywhere. Fixed by reading `thonnas.module_path` from each component's
  `thonnas-package.json` and also loading every module subdirectory's own
  `thonnas-secrets.json` before computing `secretVariableNames()`.

