https://github.com/cardstack/logger

## Integration
### Todo
- [ ] packages/authentication/cardstack/middleware.js
- [ ] packages/authentication/index.js
- [ ] packages/authentication/node-tests/authentication-test.js
- [ ] packages/drupal-auth/cardstack/authenticator.js
- [ ] packages/drupal/indexer.js
- [ ] packages/drupal/lib/document.js
- [ ] packages/drupal/writer.js
- [ ] packages/elasticsearch/client.js
- [ ] packages/elasticsearch/searcher.js
- [ ] packages/email/messenger.js
- [ ] packages/ephemeral/service.js
- [ ] packages/git/indexer.js
- [ ] packages/git/node-tests/indexer-test.js
- [ ] packages/git/writer.js
- [ ] packages/github-auth/cardstack/indexer.js
- [ ] packages/hub/bin/cardstack-hub.js
- [ ] packages/hub/code-generators.js
- [ ] packages/hub/diff-log-formatter.js
- [ ] packages/hub/docker-container/ember-connection.js
- [ ] packages/hub/docker-container/orchestrator.js
- [ ] packages/hub/docker-host/build-image.js
- [ ] packages/hub/docker-host/hub-connection.js
- [ ] packages/hub/indexers.js
- [ ] packages/hub/main.js
- [ ] packages/hub/middleware-stack.js
- [ ] packages/hub/plugin-loader.js
- [ ] packages/hub/schema-loader.js
- [ ] packages/hub/schema/grant.js
- [ ] packages/hub/searchers.js
- [ ] packages/hub/table-log-formatter.js
- [ ] packages/hub/writers.js
- [ ] packages/jsonapi/middleware.js
- [ ] packages/jsonapi/node-tests/middleware-test.js
- [ ] packages/mock-auth/cardstack/indexer.js
- [ ] packages/plugin-utils/logger.js
- [ ] packages/postgresql/indexer.js
- [ ] packages/postgresql/node-tests/pg-server/postgresql.conf
- [ ] packages/postgresql/writer.js
- [ ] packages/test-support-messenger/messenger.js
- [ ] packages/test-support/prepare-node-tests.js


### Initial state
Instantiations of the current logger:
```
🚀 cardstack$ git grep plugin-utils/logger
packages/authentication/cardstack/middleware.js:const log = require('@cardstack/plugin-utils/logger')('auth');
packages/authentication/index.js:const log = require('@cardstack/plugin-utils/logger')('auth');
packages/authentication/node-tests/authentication-test.js:const logger = require('@cardstack/plugin-utils/logger');
packages/drupal-auth/cardstack/authenticator.js:const log = require('@cardstack/plugin-utils/logger')('drupal-auth');
packages/drupal/indexer.js:const logger = require('@cardstack/plugin-utils/logger');
packages/drupal/lib/document.js:const log = require('@cardstack/plugin-utils/logger')('drupal');
packages/drupal/writer.js:const log = require('@cardstack/plugin-utils/logger')('drupal');
packages/elasticsearch/client.js:const logger = require('@cardstack/plugin-utils/logger');
packages/elasticsearch/searcher.js:const logger = require('@cardstack/plugin-utils/logger');
packages/email/messenger.js:const logger = require('@cardstack/plugin-utils/logger')('email');
packages/ephemeral/service.js:const log = require('@cardstack/plugin-utils/logger')('ephemeral');
packages/git/indexer.js:const logger = require('@cardstack/plugin-utils/logger');
packages/git/node-tests/indexer-test.js:const logger = require('@cardstack/plugin-utils/logger');
packages/git/writer.js:const logger = require('@cardstack/plugin-utils/logger');
packages/github-auth/cardstack/indexer.js:const log = require('@cardstack/plugin-utils/logger')('github-auth/indexer');
packages/hub/bin/cardstack-hub.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/code-generators.js:const log = require('@cardstack/plugin-utils/logger')('code-gen');
packages/hub/diff-log-formatter.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/docker-container/ember-connection.js:const log = require('@cardstack/plugin-utils/logger')('ember-connection');
packages/hub/docker-container/orchestrator.js:const log = require('@cardstack/plugin-utils/logger')('orchestrator');
packages/hub/docker-host/build-image.js:const log = require('@cardstack/plugin-utils/logger')('hub/build-image');
packages/hub/docker-host/hub-connection.js:const log = require('@cardstack/plugin-utils/logger')('hub/hub-connection');
packages/hub/indexers.js:const log = require('@cardstack/plugin-utils/logger')('indexers');
packages/hub/main.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/middleware-stack.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/plugin-loader.js:const log = require('@cardstack/plugin-utils/logger')('plugin-loader');
packages/hub/schema-loader.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/schema/grant.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/searchers.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/table-log-formatter.js:const logger = require('@cardstack/plugin-utils/logger');
packages/hub/writers.js:const logger = require('@cardstack/plugin-utils/logger');
packages/jsonapi/middleware.js:const logger = require('@cardstack/plugin-utils/logger');
packages/jsonapi/node-tests/middleware-test.js:const log = require('@cardstack/plugin-utils/logger')('jsonapi-test');
packages/mock-auth/cardstack/indexer.js:const log = require('@cardstack/plugin-utils/logger')('mock-auth/indexer');
packages/postgresql/indexer.js:const logger = require('@cardstack/plugin-utils/logger');
packages/postgresql/writer.js:const logger = require('@cardstack/plugin-utils/logger');
packages/test-support-messenger/messenger.js:const logger = require('@cardstack/plugin-utils/logger')('messengers');
packages/test-support/prepare-node-tests.js:    require('@cardstack/plugin-utils/logger');
```

Current formatter registration and usage:
```
🚀 cardstack$ git grep registerFormatter
packages/hub/diff-log-formatter.js:logger.registerFormatter('p', format);
packages/hub/table-log-formatter.js:logger.registerFormatter('t', format);
packages/plugin-utils/logger.js:  registerFormatter(letter, func) {
packages/plugin-utils/logger.js:logger.registerFormatter = function(letter, func) {
packages/plugin-utils/logger.js:  global.__cardstack_global_logger.registerFormatter(letter, func);
🚀 cardstack$ git grep '%p'
packages/elasticsearch/client.js:    // Not stable. Generate some useful debug info about why.  The %p
packages/elasticsearch/client.js:    this.log.info("mapping diff: %p", { left: have, right: combined });
packages/postgresql/node-tests/pg-server/postgresql.conf:                               # placeholders: %p = path of file to archive
packages/postgresql/node-tests/pg-server/postgresql.conf:                               # e.g. 'test ! -f /mnt/server/archivedir/%f && cp %p /mnt/server/archivedir/%f'
packages/postgresql/node-tests/pg-server/postgresql.conf:                                       #   %p = process ID
Binary file packages/tools/public/Avenir.ttc matches
🚀 cardstack$ git grep %t
packages/hub/plugin-loader.js:// provides "%t" in debug logger
packages/hub/plugin-loader.js:      log.info("=== found installed plugins===\n%t", () => summarize(output, allFeatures));
packages/hub/plugin-loader.js:  log.debug('=== plugin dependency graph ===\n%t', () => Object.keys(dependsOn).map(k => dependsOn[k].map(v => [k,v])).reduce((a,b) => a.concat(b)));
packages/plugin-utils/logger.js:      throw new Error("namespace collision in log formatters for %t");
packages/postgresql/node-tests/pg-server/postgresql.conf:                                       #   %t = timestamp without milliseconds
```