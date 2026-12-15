---
description: Every setting of fylr.yml with its default, explained in comments
---

# fylr.example.yml

Every key shows the default fylr runs with; sample values are comments next to their key. For an installation, start from [this](https://raw.githubusercontent.com/programmfabrik/fylr-gitbook/main/_assets/fylr.yml) instead.

If you start your hierarchy in fylr.yml with `fylr+:` instead of `fylr:`, then defaults are used where not explicilty overwritten. Defaults see [fylr.default.yml](fylr.default.yml.md)

{% code title="fylr.example.yml" %}
```yaml
## - Some of the regexs to check for versions might require modifications
## - All relative paths described in the file are relative to the directory of
##    the config file that sets them, unless otherwise stated
## - All ports described in the file are formatted to work with Golang net/http package
##
## Multiple config files can be parsed (use -c ... -c ... -c ...).
##   The following rules apply:
##   - For maps the whole map is replaced, unless the key which holds the map
##     ends in a plus. If it ends in a minus, values are removed from a map.
##   - For slices the whole slice is replaced. If the key ends in a +, values
##     are appended, if it ends in a "-" values are removed. If it ends in "<",
##     values are prepended.
##   - Other values are overwritten
##   - One file can hold several of these keys for the same map or slice, such
##     as "paths:" together with "paths+:". They apply in a fixed order,
##     whatever their order in the file: the key without a suffix first
##     (replace), then "<" (prepend), then "+" (append or merge), then "-"
##     (remove).
##
## To set the externalURL and the sqlite database name in a minimum fylr.yml one could do:
##
## ---fylr.yml---
##   fylr+:
##     externalURL: "http://localhost"
##     db+:
##       dsn: mysqlite.db
## --------------
##
## The "+" on the top level and for "db" is needed to tell fylr to merge the map
## rather than overwriting it. If the .yml uses "fylr" instead (no "+") the
## default config will be replaced.
##
## Environemnt allows to overwrite the fylr.yml All variables are read in
## upper-case. For the path to deeper variables, use "_" as separator. Supported
## types: string, []string. To fill []string, use a JSON array.
##
## Example: FYLR_DB_DSN="host=localhost port=5432 user=fylr dbname=test"
## FYLR_DB_DRIVER="postgres"
##
## Use --env-prefix on the command line to overwrite the FYLR_ default

# All config is below "fylr"
fylr:

  # Name of the instance (mandatory). It is used as prefix for the bucket
  # names and elastic indexes. The name must match regexp [a-z][a-z0-9\-_]*[a-z0-9]:
  # All small letters, start with a letter, followed by small letter, a number, dash or
  # underscores, ending in letter or number. Must be between 3 and 32 bytes.
  name: "fylr"

  # Public external url of the server. This url needs to be fully qualified. If
  # you change this url for an existing database, a re-index is needed to update
  # all object caches (which store the URL). This re-index can be started from
  # /inspect/system.
  #
  # This URL has to be part of your license, except testing as root or on localhost.
  #
  # fylr will redirect all incoming requests to this externalURL, unless there is
  # a reverse proxy source matching in fylr.services.webapp.reverseProxy.custom.
  externalURL: "http://localhost"

  # trustedProxies (default: none): peers allowed to name the client in
  # "x-real-ip" or "x-forwarded-for", as CIDRs or single addresses. Loopback is
  # always trusted. From any other peer the headers are ignored, the peer is the
  # client, and a warning is logged once per peer per hour.
  #
  # From a trusted peer the client is "x-real-ip", else the last entry of
  # "x-forwarded-for": the address the proxy saw, while entries before it come
  # from the caller. If a header appears more than once, its last line counts.
  #
  # The proxy has to set or remove "x-real-ip": one that only appends to
  # "x-forwarded-for" (Apache, HAProxy) passes a caller's "x-real-ip" through.
  # With several proxies in a row, the one next to fylr has to set "x-real-ip"
  # to the client address.
  #
  # The client IP decides IP-subnet-filtered groups, the failed-login lockout
  # and the address in the audit log. List only addresses nothing but the proxy
  # can connect from.
  #
  #   trustedProxies:
  #     - "192.168.1.10"
  #     - "10.42.0.0/16"
  #
  # As environment variable: FYLR_TRUSTEDPROXIES='["192.168.1.10","10.42.0.0/16"]'
  trustedProxies: []

  # The license file can also be uploaded into the fylr webfrontend as root.

  # licenseFile (default: none). Path to license file, e.g. "license.json".
  # This is used as default if nothing is set in the baseconfig. This setting
  # is mutually exclusive with fylr.license.
  licenseFile: ""

  # license: Inline JSON of license.  This is used as default if nothing is set
  # in the baseconfig. This setting is mutually exclusive with fylr.licenseFile
  # above, so only one of the two can be set at a time.
  license: ""

  # licenseServer (default: "https://pfcrm.programmfabrik.de/pfcrm/license").
  # fylr posts its license to this URL every 6 hours and installs the newer
  # version the server answers with, if there is one. With the license it
  # sends its externalURL and its version (headers X-Fylr-External-Url and
  # X-Fylr-Version), so the license server can tell the instances of one
  # license apart. The update can be turned off in the base config (license
  # management), e.g. for an instance without outgoing internet access. An
  # empty value turns it off for this fylr.yml.
  licenseServer: "https://pfcrm.programmfabrik.de/pfcrm/license"

  # encryptionKey is used to AES-encrypt sensitive information before writing it
  # to the database. It must be 32 bytes long. The encryptionKey must be
  # provided to decrypt encrypted data from the database. With no encryption
  # key, the data will not be encrypted. Default is empty.
  encryptionKey: ""

  # stdErrFile redirects all output to stderr to the given file when fylr is run
  # as a server. If the file cannot be created for writing, fylr will not start.
  # The file path is relative to fylr's working directory.
  stdErrFile: ""

  # for development only
  debug:
    # Skip term creation
    skipTerms: false
    # pluginProbeTimeoutSec / pluginDownloadTimeoutSec cap a WHOLE plugin
    # source operation, which the debug.http transport timeouts cannot: a
    # source that answers headers and then trickles the body, and the
    # probe's retry loop. Meant for the apitests (see url_source_simulate)
    # — 0 or unset = defaults: probe 60, download 900 seconds.
    pluginProbeTimeoutSec: 60
    pluginDownloadTimeoutSec: 900
    # http tunes fylr's outbound http client, used app-wide (plugin source
    # fetches, webhooks, execserver callbacks, emails, backups, ...; only
    # eas/rput keeps its own SSRF-guarding client). Connect, TLS handshake
    # and the wait for response headers are bounded so a stalled remote
    # cannot hang fylr. 0 or unset = defaults: dial 10, TLS handshake 10,
    # response header 30 seconds.
    http:
      dialTimeoutSec: 10
      tlsHandshakeTimeoutSec: 10
      responseHeaderTimeoutSec: 30
      # disableHttp2 turns off http/2 for this client (successor of
      # debug.disableHttp2Client, which is still honored). Default: http/2 on.
      disableHttp2: false
      # urls treats requests whose url matches (RE2, unanchored) specially;
      # the first matching rule wins. A rule either SIMULATES a broken
      # source (TEST-ONLY; the url is never dialed): simulate "timeout"
      # hangs until the fetch budget expires like a black-holed connection,
      # "refused" fails immediately, "status" answers with the given HTTP
      # status and the headers of "headers", "redirect" answers 302 to the
      # url the request's own query parameter "to" names — or it fine-tunes
      # the client for the matched urls with the same knobs as above
      # (dialTimeoutSec, tlsHandshakeTimeoutSec, responseHeaderTimeoutSec,
      # disableHttp2; 0/unset = inherit).
      #
      # Three optional fields narrow a rule. "methods" limits it to the
      # listed HTTP methods (upper case; empty = any). "times" makes it stop
      # after that many matching requests, so the source recovers and later
      # requests go out for real — the way to test that a retry SUCCEEDS
      # rather than merely happens. "headers" sets response headers on a
      # simulated status.
      #
      # The tuning knobs reach every fylr http client EXCEPT eas/rput, which
      # builds its own SSRF-guarding transport; the simulate rules do reach
      # rput, so a throttling source can be tested end to end.
      #
      # Default is no rules. Entries look like:
      #   - match: "^http://sim-plugin-status\\.invalid/"
      #     simulate: status
      #     status: 503
      #   - match: "^https://github\\.com/"
      #     disableHttp2: true
      #     responseHeaderTimeoutSec: 60
      #
      # A worked example — a source that rate-limits us and then lets us in,
      # as test/api/eas/rput/throttled_source drives it. The url carries a
      # marker so the rule only ever touches that suite's own requests:
      #
      #   - match: "rput_sim=check_throttle"
      #     simulate: status
      #     status: 429
      #     # the HEAD check answers 429 three times (the first request plus
      #     # its two retries) and so does the GET it then falls back to; the
      #     # fifth request is served for real, so the upload only succeeds
      #     # if the GET brings a retry budget of its own
      #     times: 4
      #     headers:
      #       # read as seconds, or as an HTTP date; capped at 10 minutes
      #       Retry-After: "1"
      #
      #   - match: "rput_sim=worker_throttle"
      #     simulate: status
      #     status: 429
      #     # GET only, so CheckRemoteFile's HEAD passes and the upload is
      #     # accepted; the 429 hits the download in the file worker, which
      #     # requeues the job for the delay the source named instead of
      #     # putting the file into error
      #     methods: [GET]
      #     times: 1
      #     headers:
      #       Retry-After: "1"
      urls: []
    # Don't announce plugins bundle on /api/plugin
    noPluginsBundle: false
    # Simulate local status
    localStatus: "" # purge, reindex, startup, ready
    # This setting skips the sometime expensive permission check
    # on the /api/eas/download endpoint. However, there is still
    # some security left, the link is checked against a valid hash
    # of the file which needs to be provided.
    easDownloadSkipCheckRights: false
    # Allow management of indices in Elasticsearch cluster, such as
    # viewing and deleting an index.
    # The indices visible there are not limited to those associated
    # to the fylr instance.
    inspectEnableElasticIndices: false
    # Enables the SQL console /inspect/sqlquery/: users with system.root (and
    # whoever has the backend secret, on the backend port) run any query that
    # fits into a read-only transaction. It runs as the database user of
    # db.dsn and reads everything that user may read: all of fylr's data, and
    # for a PostgreSQL superuser more, such as files on the database server.
    # Enable it only to diagnose a problem and switch it off afterwards, with a
    # database user that is not a superuser; to check the user:
    #   SELECT rolsuper FROM pg_roles WHERE rolname = '<user of db.dsn>';
    # The PostgreSQL container of the docker-compose installation creates its
    # POSTGRES_USER as a superuser.
    inspectEnableSqlQuery: false
    # Show environment on /inspect/ home page.
    inspectShowEnvironment: false
    # Outputs object loader timing and load depth information. This setting can also
    # be set in the base config.
    logTimings: false
    # Set to true to disable loading standard from cache. This can help to
    # investigate indexer problems.
    objectLoadDisableCache: false
    # indexerDebug can be set to output statistics & memory allocation information
    # during object indexing. Defaults to false.
    indexerDebug: false
    # indexerNestedNotIncludeInRoot can be set to not include nested documents
    # in the root document. If set, queries are wrapped into the nested index
    # if they are not already inside a "type": "nested". This is for development
    # purposes only. If you change this option, a re-index is required.
    indexerNestedNotIncludeInRoot: false
    # disableOpenapiDocsCache can be set to not cache OpenAPI specs. This is useful
    # when writing documentation.
    disableOpenapiDocsCache: false
    # disableHttp2Client disables HTTP2 for client connections. Set this to true
    # if you are experiencing difficulties connecting to certain web servers for
    # file upload. E.g. with "stream error". DEPRECATED, use the successor
    # debug.http.disableHttp2 above (this one is still honored). Not set
    # here, as fylr reports every deprecated key it finds.
    # disableHttp2Client: false
    # twoFactorTestCodes puts the currently valid authenticator code into an
    # X-Fylr-Totp-Code header on the 2FA setup and verify pages, so an
    # automated test can complete the TOTP flow (the counterpart of the
    # X-Fylr-Two-Factor-Code header on the OTP mail). TEST-ONLY: with this on,
    # anyone who can load the page can pass the second factor.
    twoFactorTestCodes: false
    # fileQueueStaleAfterSec overrides how long a claimed file_queue item may
    # go without a heartbeat from its dispatcher before it counts as orphaned:
    # another fylr requeues it, and /inspect reports it as stalled. 0 or unset
    # = the default of 900 (15 minutes). A claim names the fylr that holds it,
    # and the claims of a fylr that stopped are requeued within a minute
    # whatever this says; the heartbeat is the fallback for claims a fylr
    # before 6.35 made. Meant for the topology apitests, which shrink it to see
    # that killing a fylr does not strand its claimed jobs.
    fileQueueStaleAfterSec: 900
    # fileActionDelayMs makes every file-queue item sleep this long before its
    # action runs, outside any execserver slot — a load test's stand-in for
    # slow storage, where an item spends most of its life fetching and
    # writing rather than converting. 0 (the default) is off.
    fileActionDelayMs: 0
    # label marks this instance as a non-production one. The web frontend shows
    # it as a banner above the application and names it in "about fylr". Empty
    # (the default) means no banner. A deployment that manages instances
    # automatically typically stamps the binary's name and version here.
    label: ""

  # optional, set environment. This can be used to set FYLR_CMD_* inside the
  # fylr.yml, e.g.
  #   env:
  #     FYLR_CMD_PG_DUMP: ./services/bin/pg_dump
  env: {}

  # tempDir is used by api/system/backup and the export to during a TAR
  # production. With no tempDir given the system defaults temp dir is used. This
  # tempDir gets not cleaned up automatically by FYLR.
  tempDir: ""

  # Settings for the "logger" (we use https://github.com/rs/zerolog)
  logger:
    # Set to "json" or "console". Default: "console"
    format: "console"
    # Set zerolog log level: trace, debug, info, warn, error, fatal, panic
    # default to "info".
    # At debug and trace, the log entry of a failing execserver command lists
    # the environment the command ran with, values included: configuration and
    # credentials set as environment variables end up in the log.
    level: "info"
    # timeFormat is the Go representation to format the time in the log output.
    # zerolog's time keeping resolution is always set to milliseconds by FYLR.
    # example values and their effect:
    #  "2006-01-02 15:04:05" a template (recommended. 1 to 6 mark the fields)
    #   see https://pkg.go.dev/time#example-Time.Format for details
    #  "" results in time only (console format) or seconds since 1970 (json format)
    #  "UNIXMS" milliseconds since 1970 (json format only)
    #  "UNIXMICRO" microseconds since 1970 (json format only)
    # Defaults to ""
    timeFormat: "2006-01-02 15:04:05Z07"
    # turn off color for zerolog's underlying ConsoleWriter
    # format: "console" only.
    noColor: false
    # add hostname to log output
    addHostname: false
    # add remote addr to log output
    addRemoteAddr: false
    # wrong password log level, set the level for wrong password output
    wrongPasswordLevel: debug

  # data is stored in a database, FYLR supports sqlite, postgres & CockroachDB
  db:
    # driver is "sqlite3", "postgres" or "cockroach". fylr does not start on
    # a server of the other kind than the driver names, and on postgres or
    # CockroachDB only when the database runs fylr's transactions at READ
    # COMMITTED: on postgres default_transaction_isolation must be 'read
    # committed', its default, on CockroachDB the cluster setting
    # sql.txn.read_committed_isolation.enabled must be on, the default of
    # CockroachDB 26.3.
    driver: sqlite3

    # dsn is the sqlite file, or the connection string of a PostgreSQL or
    # CockroachDB user owning the given db (with LOGIN and INHERIT, which are
    # defaults for CREATE USER anyway), e.g.
    #   driver: postgres
    #   dsn: "host=localhost port=5432 user=fylr password=fylr dbname=fylr sslmode=disable"
    # or
    #   driver: cockroach
    #   dsn: "host=localhost port=26257 user=fylr password=fylr dbname=fylr sslmode=verify-full sslrootcert=certs/ca.crt"
    dsn: "fylr.db"

    # https://golang.org/pkg/database/sql/#DB.SetMaxOpenConns default: 90, below
    # PostgreSQL's default max_connections of 100. At least: 4 +
    # elastic.parallel (the file dispatcher sizes itself). Two of these
    # connections will be dedicated to a separate connection pool managing
    # the sequences. One more connection, not counted here, holds fylr's
    # server-wide locks while one is held or awaited (config saves, indexing,
    # WebDAV locks), on CockroachDB it only takes, renews and releases them.
    # It is not recommended to set it to 0 (unlimited), as this can
    # possibly open too many connections for the OS to handle. Also, since each
    # request to the API will query the database at least once, this setting
    # doubles as a rate throttler. (Postgres and CockroachDB only)
    maxOpenConns: 90

    # https://golang.org/pkg/database/sql/#DB.SetMaxIdleConns, default: 10
    # This has to be not more than maxOpenConns. 0 keeps no idle connection,
    # so every transaction opens a new one.
    maxIdleConns: 10

    # https://golang.org/pkg/database/sql/#DB.SetConnMaxIdleTime, default: 30
    # A pooled connection that has been idle for this many seconds is closed
    # and its database backend released. A busy server keeps reusing its
    # connections and is unaffected; a quiet server frees up to maxIdleConns
    # backends instead of pinning them open forever. This matters when many
    # fylr instances share one PostgreSQL server. 0 keeps idle connections
    # open with no time limit. The shipped default is 30; note that a db:
    # block without the + suffix replaces the shipped block, so write db+:
    # to keep this and the maxOpenConns / maxIdleConns defaults.
    connMaxIdleTimeSec: 30

    # https://golang.org/pkg/database/sql/#DB.SetConnMaxLifetime, default: 0
    # Maximum total age of a pooled connection in seconds; after that it is
    # closed and a fresh one is opened on demand. Useful if connections must
    # be recycled, e.g. behind a connection proxy or load balancer. 0 means
    # connections live as long as they are usable.
    connMaxLifetimeSec: 0

    # The init block is used to pre-fill the database when its created or purged.
    init:
      # Path to base config file. If set, on a fresh install or after a purge this
      # file is used and preloaded into the base config. The format of the file is
      # JSON in API format. Defaults to "", which starts with an empty base
      # config. The empty base config uses defaults which are defined in
      # resources/baseconfig/baseconfig.yml. Unset keys (from a partial base
      # config file), are set to their defaults.
      configFile: ""

      # Inline base config. Works like configFile but used the inlined
      # baseconfig setting in this .yml file. Runs after configFile, so
      # everything in config overwrites settings from configFile. Default is
      # empty.
      config:
        system:
          config:
            # location_defaults map accepts location ids as well as names:
            location_defaults:
              originals: file
              versions: file
              backups: file
      # To setup purgeable locations:
      #       purge:
      #         allow_purge: true
      #         purge_storage: true

      # preconfigure locations for empty databases
      locations:
        # the location's name can be any string which you choose
        #
        # Inside the storage location fylr will create a structure like this:
        #
        # [prefix/]fylr-UUID/originals
        # [prefix/]fylr-UUID/versions
        # [prefix/]fylr-UUID/backups
        #
        # The driver "file" will create directories inside the configured
        # top level directory but never remove them. So, if you use purge
        # a lot, FYLR will leave empty directories on disk.
        file:
          # The kind is either "file" or "s3" or "azure" (see below)
          kind: file
          # Each location can configure a prefix which will
          # be attached before the file to be created
          prefix: ""
          # Set to true if files in this location can be
          # purged by FYLR (if the purge api call is used)
          allow_purge: false
          # read_only (any kind) lets fylr read what is already in the location
          # but never write or delete there: uploads and purges into it fail
          # with LocationReadOnly. For an archive or a mounted share that must
          # stay untouched. Default false.
          read_only: false
          config:
            file:
              dir: "files"
              # remote_url_prefix maps remote URLs back onto this location:
              # /inspect/files, run with the option
              # "map_to_local_file_storage", treats a file whose remote URL
              # starts with this prefix as already lying in this location
              # instead of fetching it again. Default empty (no mapping).
              remote_url_prefix: ""
        # Further locations are further entries, e.g. an S3 bucket and an
        # Azure container:
        #
        #   mys3:
        #     kind: s3
        #     prefix: "apitest/"
        #     allow_purge: true
        #     config:
        #       s3:
        #         bucket: apitest
        #         endpoint: "127.0.0.1:9000"
        #         accesskey: "minioadmin"
        #         secretkey: "minioadmin"
        #         region: "us-east-1"
        #         ssl: false
        #         # pathstyle addresses the bucket as <endpoint>/<bucket>/<key>
        #         # instead of the virtual-host form <bucket>.<endpoint>/<key>.
        #         # Defaults to TRUE (also for locations configured before this
        #         # key existed), which is what minio, ceph radosgw and most
        #         # S3-compatible servers want. Set it to false for providers that
        #         # require virtual-host addressing, e.g. AWS S3 itself.
        #         pathstyle: true
        #   myazure:
        #     kind: azure
        #     allow_purge: true
        #     config:
        #       azure:
        #         # The name of the container is required. It is created if it doesn't exist.
        #         container: fylr
        #         # You can provide a connection string OR the single settings account_name, account_key and endpoint_suffix
        #         connection_string: "DefaultEndpointsProtocol=https;AccountName=azure;AccountKey=l/fnF4kp...==;EndpointSuffix=core.windows.net"
        #         account_name: "azure"
        #         account_key: "l/fnF4kp..."
        #         # optional endpoint suffix (default to core.windows.net)
        #         endpoint_suffix: "core.windows.net"

  locations:
    # allowedDirs lists the directories in which a storage location of kind
    # "file" may keep its files when it is created through the API
    # (/api/v1/system/location) or its dir is changed there. Its dir must be
    # one of these directories or lie below one; symlinks are resolved
    # before the comparison. A relative entry resolves against the directory
    # of the config file it is written in, like the other paths here, but a
    # relative location dir resolves beside the fylr executable: where the
    # two directories differ, write absolute paths. Default empty: no file
    # location can be created through the API.
    #
    # Not checked: the locations under db.init.locations above, and a saved
    # location whose dir stays what it is.
    allowedDirs: []
    # allowedDirs:
    #   - "/srv/fylr/files"

  plugin:
    # load plugins at startup. the loader crawls the given directories
    # and loads given files for plugin config files, ending in ".yml".
    # Missing paths are logged as warnings and skipped. A disk plugin
    # registered through PUT /api/v1/plugin/manage must lie inside one of
    # these directories. e.g.
    #   paths:
    #     - ../../../fylr-plugins/fylr_example
    paths: []
    # urls load plugins from zip files at startup, e.g.
    #   urls:
    #     - https://github.com/programmfabrik/fylr-plugin-formula-columns/releases/download/v0.1.2/fylr-plugin-formula-columns.zip
    urls: []
    # marketplace configures the in-app plugin marketplace (the plugin shop,
    # GET /plugin/marketplace). Programmfabrik's curated catalog is built
    # into fylr and pulled at request time (cached), so the offer can change
    # without a fylr release. Set enabled to false to remove the marketplace
    # from the plugin manager; fylr then never fetches the plugin catalog
    # (for air-gapped installations, or when plugins are chosen centrally).
    marketplace:
      enabled: true
      # sources offer additional catalogs on top of the built-in one, each
      # either inline or a URL to a JSON document of the same shape. An
      # optional privateKey (base64 X25519) opens sealed plugins the source
      # offers. e.g.
      #   sources:
      #     - name: "my-company"
      #       url: "https://plugins.example.com/catalog.json"
      #     - name: "local"
      #       inline:
      #         plugins:
      #           - name: "my-plugin"
      #             url: "https://example.com/my-plugin.zip"
      sources: []
    # default defines the generic default for new plugins. Plugins are new when they are inserted into the database.
    default:
      enabled: false
      update_policy: "automatic"
    # defaults is a map setting defaults for the plugin registration.
    # This is configured as map with the plugin name as key, e.g.
    #   defaults:
    #     # default for fylr_example plugin
    #     fylr_example:
    #       # enabled when the plugin is first registered; unset uses
    #       # plugin.default.enabled, which is false unless set
    #       enabled: false
    #       # update_policy: automatic, always, never, defaults to automatic
    #       update_policy: "never"
    defaults: {}
    # sources limits where installed plugins may come from:
    #   any:         zip uploads, disk paths and any url (the default)
    #   marketplace: only plugins of the marketplace catalog. The plugin
    #                manager installs no zip, disk path or other url, and
    #                installed plugins that were not checked against the
    #                catalog stay disabled until they are (state
    #                "not_marketplace"). The plugins of paths and urls above
    #                are always accepted.
    # In both modes a plugin installed from a catalog url whose entry names
    # a sha256 is installed and updated only when the zip matches it; the
    # catalog, not the url's checksum, then decides when it updates.
    sources: any

  # Set to true to allow /api/settings/purge. dont use on production systems!
  allowpurge: false

  # Optional path to resources, that are all files needed by FLYR during runtime
  # (inspect, pages, etc..) If unset, fylr uses binary embedded resources (so no
  # resource folder needed in that case). Defaults to embedded. Resources are
  # overloaded, if the given directory tree doesn't contain the resource
  # requested, fylr uses the embedded resource. To see what files are loaded
  # from where use "fylr resources". This does not include the webfrontend files.
  # To overload those, you must set "fylr.services.webapp.path".
  resources: ""

  # The indexer. The configuration is below "elastic", even when Opensearch is used.
  elastic:
    # Logger used for the elastic client
    # "Text": TextLogger prints the log message in plain text.
    # "Color": ColorLogger prints the log message in a terminal-optimized plain text.
    # "Curl": CurlLogger prints the log message as a runnable curl command.
    # "JSON": JSONLogger prints the log message as JSON.
    logger: ""
    # Where to find the Elastic search index settings. If you provide your own
    # file make sure to base it on the default
    # resources/indexer/index_settings.json which is included in the distribution.
    settings: ""
    # number of parallel workers to index documents, defaults to 4 (2 with
    # sqlite, unless set), set to 0 to disable
    parallel: 4
    # number of objects per job passed to the indexer worker
    objectsPerJob: 100
    # maxMem is the cut-off JSON size in bytes for objects sent to the indexer.
    # Defaults to 25MB. Values <= 0 do NOT disable the cut-off — they fall back
    # to a built-in 100MB limit, because an unbounded bulk request would be
    # rejected by the cluster with 413 and silently lose all its documents.
    # This value is auto adjusted down to 5% below the allowed
    # http.max_content_length cluster setting as reported by the indexer.
    # Bulk requests never exceed maxMem.
    maxMem: 25mb
    # fielddata (debug feature). if set to true, fields are mapped including their fielddata
    # in the reverse index. with that, the inspect view of the indexed version of
    # the object shows a per field list of stored terms. This can be useful for debugging
    # of analyzer settings.
    fielddata: false
    # addresses of the elastic servers, see https://godoc.org/github.com/elastic/go-elasticsearch#Config for details.
    # "native:<directory>" keeps the search index in fylr itself, in that
    # directory, without OpenSearch. It is the only address then, and the
    # fylr the only backend of its database; username, password and
    # startupConnectTimeSec do not apply. A fylr that changes between
    # OpenSearch and native finds nothing until a re-index
    # (POST /api/v1/system/reindex) has filled the new index.
    #
    #   addresses:
    #     - "native:/fylr/files/search"
    addresses:
      - "http://localhost:9200"
    # username
    username: ""
    # password
    password: ""
    # startupConnectTimeSec. Number of seconds fylr tries to reach the indexer at startup. If the indexer cannot be reached fylr
    # will not start and exit. fylr will try every 5 seconds to ping the indexer. Defaults to 50.
    startupConnectTimeSec: 50

    # metadataFulltextLimit. Number of bytes to limit indexed fulltext. For files we might index fulltext information. This
    # parameter limits the number of bytes to which the fulltext is indexed. This is per language for localised fields. Defaults to "1mb".
    # The format is a human readable format like "100mb" or "100kb".
    metadataFulltextLimit: "1mb"


  # Client configuration of execserver is used
  # for syncing of files, metadata generation and plugin execution
  execserver:
    # NOTE: "parallel" is deprecated — the file dispatcher sizes its
    # own concurrency from the connected execserver pool (see the "backend"
    # section below) and the execserver auto-balances its slots. Only
    # "parallel: 0" still has an effect: it disables file processing (the
    # file dispatcher) on this fylr, e.g. for API-only nodes. "parallelHigh"
    # is ignored.
    # parallel: 0
    # addresses of the execservers. Every address names a whole execserver,
    # or a load balancer in front of a fleet of them; which services each one
    # runs is what it announces itself, see fylr.services.execserver.services.
    # A /job/<service> path on an address, the routing filter of earlier
    # versions, is refused at startup.
    addresses:
      - http://localhost:8083/
    # the maximum a callback is allowed to run
    pluginJobTimeoutSec: 2400
    # the maximum an exec job waits for a free execserver slot — every exec
    # job: file production and metadata, plugin callbacks, custom download
    # versions, IIIF tiles, XSLT exports. Nothing is connected in that time,
    # the job waits for its turn. A file job that gets no slot goes back into
    # the file queue and is tried again a minute later, as often as it takes,
    # so a batch of videos is worked through however long it waits for the
    # slots. A request whose client waits for the job (a plugin callback, a
    # custom download version) fails with an error instead. When none of the
    # addresses above is reachable at all, a job does not wait out this time:
    # the file job is requeued, the request fails at once. fylr starts and
    # serves without execservers and connects them as they come up.
    connectTimeoutSec: 120
    # the most file-queue items this fylr holds claimed at once. The file
    # dispatcher starts from its share of the connected execservers' slots
    # plus the CPU count and raises that by feedback while the queue is deep,
    # the execservers have room and fewer than half of the database
    # connections are in use — an item that spends most of its life fetching
    # its original, writing versions and indexing would otherwise leave the
    # execservers idle. More than half of the connections in use, or anything
    # waiting for one, lowers it again, below the start if it has to. 0 is
    # automatic: four times that start, at least 32, at most twice
    # fylr.db.maxOpenConns when that is set (every item in flight may hold a
    # database connection for a moment), and never below the start itself. A
    # value is a hard cap on all claimed items; one below the slots reserved for
    # high-priority items is raised to leave one normal slot. Items that need no
    # execserver, such as the sync of a resync, run in a fixed number of workers
    # of their own instead: twice the CPU count, at most a quarter of
    # fylr.db.maxOpenConns.
    maxInFlight: 0
    # WHERE AN EXECSERVER REACHES THIS FYLR
    #
    # An execserver running a job calls back for the plugin zip, file blobs,
    # progress, the job's stdin/stdout pipes and the plugin TX surface behind
    # api_tx_url. The last two must reach THIS process — their stream and their
    # open write transaction live in its memory — so the address can never be a
    # load balancer in front of several fylr replicas.
    #
    # fylr works it out on its own and none of the keys below need to be set:
    # there is one base per listener, the backend base for the execserver and
    # the API base handed to plugins. Scheme and port come from the listener,
    # the host from the address the kernel would send from towards a
    # configured execserver (the same address the execserver sees the broker
    # connection come from, which it verifies at connect time and reports in
    # /inspect).
    #
    # The two keys below set a base verbatim, scheme, host and port, and
    # nothing overrides them. Set them where fylr cannot name the address an
    # execserver reaches it on: fylr in a container or behind NAT, with an
    # execserver on another machine. Each key sets its own base only, so such
    # a setup sets both. Never a load-balanced name: a callback must reach
    # this fylr.
    #
    # callbackBackendOwnURL is the backend base, e.g.
    # "http://fylr.example.com:8081"
    callbackBackendOwnURL: ""
    #
    # callbackApiOwnURL is the API base handed to plugins, e.g.
    # "http://fylr.example.com:8080"
    callbackApiOwnURL: ""
    #
    # callbackBackendInternalURL and callbackApiInternalURL are deprecated
    # and ignored.


  # eas (External Asset Store) settings.
  eas:
    # rput controls the /api/v1/eas/rput[/bulk] endpoint, which fetches a
    # caller-supplied URL server-side and stores the response as a file.
    #
    # Because the request originates from the fylr server, it can reach
    # hosts that are otherwise not exposed to the client (loopback, the
    # fylr backend listener, Kubernetes metadata/API, internal services,
    # …). Use the blocklist below to keep authenticated callers from
    # using rput as an SSRF primitive.
    #
    # The list also applies to a file a recipe reads from an url which
    # fylr did not make itself, such as an url given as a recipe
    # parameter. The execserver fetches that file: an execserver which
    # runs as its own process takes the list from its own configuration.
    rput:
      # blockedHosts lists the hosts rput must refuse.
      # An entry matches if it is:
      #   - an IPv4 or IPv6 CIDR (e.g. "10.0.0.0/8", "fc00::/7",
      #     "169.254.0.0/16" for link-local, "169.254.169.254/32" for
      #     cloud metadata)
      #   - a bare IPv4 or IPv6 address (e.g. "127.0.0.1", "::1")
      #   - an exact hostname (case-insensitive, e.g. "example.com")
      #   - a hostname with a "*" wildcard as the entire first label
      #     ("*.example.com" matches "foo.example.com" but NOT
      #     "foo.bar.example.com" — one subdomain level only, same as
      #     the x509 wildcard certificate semantics)
      #
      # Bare IP and hostname entries may carry an optional ":port"
      # suffix to restrict the match to that one port. Without a port,
      # the entry matches every port on the host. Bracket IPv6 literals
      # when adding a port: "[::1]:8083". CIDR entries cannot carry a
      # port (a range doesn't compose with a single port — use a
      # specific host/IP if you need that).
      #
      # The URL's port is compared after resolving the scheme default
      # ("80" for http, "443" for https), so "example.com:443" also
      # matches "https://example.com" without an explicit port.
      #
      # If the URL host is a name, it is resolved and every resolved
      # address is checked against the CIDR entries; the connection is
      # then pinned to that validated IP (Host header and TLS SNI keep
      # the original hostname). This closes DNS rebinding. A request
      # which goes through a proxy (HTTPS_PROXY, HTTP_PROXY) is checked
      # the same way but not pinned: the proxy resolves the name itself.
      # Such a proxy is for outgoing requests and has to refuse internal
      # hosts on its own.
      #
      # fylr's own internal services are always blocked implicitly: the
      # backend callback base (see execserver.callbackBackendOwnURL),
      # every Elasticsearch node (elastic.addresses), every execserver
      # (execserver.addresses), and the backend / execserver listener
      # addresses (services.backend.addr, services.execserver.addr).
      # Each is auto-injected as a "host:port" entry so blocking, say,
      # the backend on localhost:8083 does NOT block arbitrary other
      # ports on localhost. A listener bound to a wildcard address
      # (e.g. ":8083") is blocked on every local interface IP. The entry
      # of a service which is configured by name matches that name; its
      # IP address is blocked by the ranges below.
      #
      # The compiled-in default (fylr.default.yml) blocks loopback,
      # link-local and private (RFC1918 / ULA) ranges. Override here for
      # your deployment — e.g. drop a private range if rput must reach an
      # internal mirror. In a config layered over fylr.default.yml,
      # "blockedHosts+:" adds to the shipped list. With an empty list
      # (`blockedHosts: []`) only fylr's own internal services stay
      # blocked (not recommended).
      #
      # To disable rput entirely (refuse every outbound URL — no
      # connection to anywhere), set the list to the two universal CIDRs:
      #   blockedHosts:
      #     - 0.0.0.0/0
      #     - ::/0
      # Every URL — IP literal or hostname-resolved — then matches.
      blockedHosts:
        - 127.0.0.0/8
        - ::1/128
        - 169.254.0.0/16
        - fe80::/10
        - 10.0.0.0/8
        - 172.16.0.0/12
        - 192.168.0.0/16
        - fc00::/7
        # Examples for name-based entries:
        # - kubernetes.default.svc
        # - *.cluster.local

  # geo controls how geo_json field values are compiled into a record's
  # _standard (the flattened, mask-driven copy used for searching, filtering
  # and display).
  geo:
    # standardMaxVertices caps how many coordinate vertices a single geo
    # shape may contribute to _standard.
    #
    # A geo_json field can legitimately hold very large geometries — a country
    # border at metre resolution is millions of vertices. Copying such a value
    # verbatim into _standard bloats every record that links it (and the
    # derived geo_shape in the search index). To bound that, any shape with
    # more than standardMaxVertices vertices is simplified with the
    # Ramer-Douglas-Peucker algorithm — which drops vertices lying close to the
    # line between their neighbours, so the silhouette stays faithful — until
    # it fits the budget, before the copy is stored in _standard.
    #
    # This only affects the _standard copy. The original field value always
    # keeps full precision; downloads, exports and the field's own index are
    # unchanged.
    #
    #   - omit the key   → default (100)
    #   - a positive N   → simplify any shape over N vertices down to <= N
    #   - 0              → disabled; full geometry copied into _standard
    #
    # The cap applies per shape; a FeatureCollection with several large
    # polygons has each polygon bounded independently. For pathological inputs
    # dominated by the number of sub-shapes rather than vertices along them
    # (e.g. thousands of tiny polygons) RDP cannot reach the target and the
    # result is the minimal-vertex form, which may still exceed it.
    standardMaxVertices: 100

  # twoFactor configures two-factor authentication. Whether 2FA is demanded at
  # all, and which methods are offered, belongs to the base config and is set
  # per instance through the API / frontend — only the timing of the emailed
  # one-time code and the limits on wrong codes are fixed here, in fylr.yml.
  twoFactor:
    # otpLifetimeSec is how long an emailed one-time code stays valid.
    # Defaults to 3600 (one hour), deliberately generous: mail relays can
    # delay externally addressed mail by many minutes, and a code that expires
    # before it arrives locks the user out of a login they answered correctly.
    otpLifetimeSec: 3600
    # maxVerifyAttempts is how many wrong guesses of an emailed code are
    # allowed before it is invalidated and the user is sent back to the login
    # form for a fresh one. This is what bounds guessing a 6-digit code over
    # its lifetime, so raise it only together with a shorter otpLifetimeSec.
    # Defaults to 3.
    maxVerifyAttempts: 3
    # maxWrongCodesPerUser is how many wrong two-factor codes a user may enter
    # within wrongCodesMinutes, counted over all client addresses together.
    # Once it is reached, the password login of the user is refused as locked
    # until the oldest of these codes is older than wrongCodesMinutes, and a
    # pending challenge takes no further code. Only someone who knows the
    # password gets to enter a code, so nobody can lock a user out with this
    # limit by knowing the login name alone. Apart from this limit, every wrong
    # code counts as a failed login for the lock-out per user and client
    # address of the base config (password, block client). 0 = no limit per
    # user. Defaults to 10.
    maxWrongCodesPerUser: 10
    # wrongCodesMinutes is the window of maxWrongCodesPerUser, in minutes.
    # Defaults to 60.
    wrongCodesMinutes: 60

  # Limits on failed password logins, on top of the lock-out per user and
  # client address of the base config (password, block client). A failed login
  # is a wrong password, an unknown login name or a wrong two-factor code.
  loginLimits:
    # maxFailedPerAddress is how many failed logins one client address may
    # cause within failedPerAddressMinutes, over all login names together.
    # Once it is reached, every password login from the address is refused
    # until the oldest of these failures is older than failedPerAddressMinutes;
    # the token endpoint answers 429 with Retry-After. IPv6 addresses are
    # counted per /64. All clients behind one proxy or NAT share the limit,
    # so set it well above the failed logins they cause together. 0 = no
    # limit. Defaults to 50.
    maxFailedPerAddress: 50
    # failedPerAddressMinutes is the window of maxFailedPerAddress, in
    # minutes. Defaults to 10.
    failedPerAddressMinutes: 10
    # maxFailedPerUser is how many wrong passwords of one user may come from
    # all client addresses together within failedPerUserMinutes. Once it is
    # reached, the user's logins are refused as locked from every address the
    # user has not logged in from before (as long as the events keep the
    # address, see the base config janitor), until the oldest of these wrong
    # passwords is older than failedPerUserMinutes. The user gets a mail when
    # the limit is reached. A new password, set by the user or an
    # administrator, ends the lock: wrong passwords before it no longer count,
    # for this limit, the lock-out per client address and twoFactor
    # maxWrongCodesPerUser. Wrong LDAP passwords count for users that have
    # logged in to fylr before, for the other LDAP accounts only
    # maxFailedPerAddress applies; a new password in the LDAP directory does
    # not end the lock. 0 = no limit.
    # Defaults to 20.
    maxFailedPerUser: 20
    # failedPerUserMinutes is the window of maxFailedPerUser, in minutes.
    # Defaults to 60.
    failedPerUserMinutes: 60


  # services which will be started. It is possible to configure a standalone
  # execserver or webapp. backend & server can only be configured together.
  services:
    # service "server" serves the API & oauth2
    api:
      # address of the api listener (with authentication)
      # if omitted, this server is not started.
      addr: ":8080"

      # Browser security headers (Referrer-Policy, X-Frame-Options /
      # frame-ancestors) are stamped on this listener's responses too — the
      # api serves browser documents (/api/page/* login pages, inline file
      # downloads) — and the origins trusted for credentialed CORS on this
      # listener come from the webapp section as well. Both browser-policy
      # lists are configured ONCE, instance-wide: webapp.frameAncestors and
      # webapp.loginAllowRedirects below.

      # for tls support ("addr" only), provide a cert and key file
      tls:
        certFile: ""
        keyFile: ""

      # webDAVHotfolderPath must be set to a folder where fylr will spin up a
      # WebDAV hotfolder with. The directory is created if it doesn't exist.
      # Only if the path is set, fylr will enable support for the drop hotfolder
      # (write only). There is no default setting configured. All fylr running
      # on one database must share this directory (a network volume): each
      # serves the hotfolder, one at a time imports the files. A fylr warns in
      # its log when another one of the database does not see its files.
      webDAVHotfolderPath: ""

      # oauth2 server settings
      oauth2Server:
        # This secret is used to sign authorize codes, access and refresh
        # tokens. If unset, a random string is used. If multiple fylr server are
        # serving the same instance, the signingSecret needs to be configured.
        # The format is a 32-byte string.
        signingSecret: ""
        # allowHttpRedirects will disable the check whether a redirect URL is
        # secure. If set to true, this setting http urls are allowed to be used
        # for redirects. Default: false.
        allowHttpRedirects: false
        # The default clients are built into the web app and other apps.
        # They are public and thus do neither need nor have a secret.
        # see https://docs.fylr.io/for-system-administrators/configuration/fylr.default
        # A client without redirectURIs gets fylr.externalURL + /oauth2/callback.
        # A client of your own, with a secret:
        #
        #   web-client:
        #     # secret must be given as bcrypt hash
        #     secret: $2y$04$81xGNnm8PS1uiIzjbos6Le3NzFaNB0goNqnBpOx7S/EyrayzJCNAq # foo
        #     # this must point to the public URL or the webapp (/oauth2/callback)
        #     redirectURIs:
        #       - http://localhost/oauth2/callback
        #     # the scopes this client needs to be granted
        #     # offline is mandatory to issue refresh tokens
        #     # others will be used in rights management
        #     scopes:
        #       - "read"
        #       - "write"
        #       - "offline"
        #     # public, set to true if this client is publicly known
        #     public: false
        #     # refuse an authorization code issued without a PKCE
        #     # code_challenge (RFC 7636), turn on once the client sends one
        #     requirePKCE: true
        #
        # In a config layered over fylr.default.yml, "clients+:" keeps the
        # default clients and "clients:" replaces them.
        clients:
          fylr-web-frontend:
            public: true
            requirePKCE: true
            redirectURIs: []
            scopes:
              - "read"
              - "write"
              - "offline"
          fylr-mobile-app:
            public: true
            requirePKCE: false
            redirectURIs:
              - "fylr.app.scheme:///"
            scopes:
              - "read"
              - "write"
              - "offline"
          ci-hub:
            public: true
            requirePKCE: false
            redirectURIs:
              - "https://live.ci-hub.com/api/v1/auth/login/fylr"
              - "https://dev.ci-hub.com/api/v1/auth/login/fylr"
              - "https://stage.ci-hub.com/api/v1/auth/login/fylr"
              - "https://ci-hub.net/api/v1/auth/login/fylr"
              - "https://api.ci-hub.com/auth/login/fylr"
              - "https://identity.ci-hub.com/auth/login/fylr"
              - "https://ci-hub.azurewebsites.net/api/v1/auth/login/fylr"
              - "https://ci-hub-beta.azurewebsites.net/api/v1/auth/login/fylr"
              - "https://ci-hub-test.azurewebsites.net/api/v1/auth/login/fylr"
              - "http://localhost:8080/api/v1/auth/login/fylr"
            scopes:
              - "read"
              - "write"
              - "offline"
          linkrui:
            public: true
            requirePKCE: false
            redirectURIs:
              - "https://fylr.linkrui.com/oauth"
              - "https://stage-fylr.linkrui.com/oauth"
            scopes:
              - "read"
              - "write"
              - "offline"

    # service backend is used for /inspect and by the execserver as callback
    # to get installed plugins and to update progress during execution.
    # Every request needs the instance's BACKEND_SECRET (system config, created
    # at setup) in the X-Fylr-Backend-Secret header or a url fylr signed with
    # it; /, /healthz and /metrics are open. The webapp's /inspect proxy sends
    # the secret for root sessions.
    backend:
      # address of the server listener
      # if omitted, this server is not started
      addr: :8081

      # Browser security headers (Referrer-Policy, X-Frame-Options /
      # frame-ancestors) are stamped on this listener's responses too — the
      # backend port serves the /inspect pages directly — and the origins
      # trusted for credentialed CORS on this listener come from the webapp
      # section as well. Both browser-policy lists are configured ONCE,
      # instance-wide: webapp.frameAncestors and webapp.loginAllowRedirects
      # below.
      # for tls support ("addr" only), provide a cert and key file
      tls:
        certFile: ""
        keyFile: ""
      # provide the /inspect URL endpoint
      inspect:
        # backup: if configured, /inspect/migration can be used to migrate
        # instances.
        backup:
          # Path is needed if you want to use /inspect/migration of this
          # instance. Disk path to backup, e.g. /tmp/migration. Is created if
          # not present. Each backup gets its own subdirectory.
          path: ""

    # oauth2 client + web client
    webapp:
      # listener for the webapp
      addr: ":80"
      # For tls support ("addr" only), provide a cert and key file
      tls:
        # certFile contains the certificate in pem Format and optionally
        # intermediate chain certificates below in the same file, e.g.
        # "server.crt" and "server.key". The listener serves https when both
        # are set.
        certFile: ""
        keyFile: ""

        # forward requests to fylr.services.webapp.addr (the port of the) webserver.
        # Typically you use ":80" for the forward http and ":443" for webapp.addr.
        # Default is "" (off)
        # With letsEncrypt configured below, this is used for:
        #forwardHttpAddr: ""    # use port 443, letsencrypt challenge_type=tls-alpn-01
        #forwardHttpAddr: ":80" # use port  80, letsencrpyt challenge_type=http-01
        forwardHttpAddr: ""

        # Automatic certificate management can be enabled using the "letsencrypt"
        # property. With this setting, fylr automatically retrieves and renews
        # an certificate for the domain of fylr.externalURL.
        # The letsEncrypt block switches this on by being there, so it is
        # shown commented out:
        #
        # letsEncrypt:
        #   # email is used to register the certificate with Let's Encrypt
        #   email: you@example.com
        #
        #   # CA overwrites the default CA für Let's Encrypt. If unset, the
        #   # default CA is "https://acme-v02.api.letsencrypt.org/directory"
        #   CA: ""
        #
        #   #  EAB (External Account Binding) contains information
        #   #  necessary to bind or map an ACME account to some
        #   #  other account known by the CA.
        #   #
        #   #  External account bindings are "used to associate an
        #   #  ACME account with an existing account in a non-ACME
        #   #  system, such as a CA customer database."
        #   #
        #   #  "To enable ACME account binding, the CA operating the
        #   #  ACME server needs to provide the ACME client with a
        #   #  MAC key and a key identifier, using some mechanism
        #   #  outside of ACME." §7.3.4
        #   externalAccount:
        #     # "The key identifier MUST be an ASCII string." §7.3.4
        #     keyId: ""
        #
        #     # "The HMAC key SHOULD be provided in base64url-encoded
        #     # form, to maximize compatibility between non-ACME
        #     # provisioning systems and ACME clients." §7.3.4
        #     hmacKey: ""
        #
        #   # useStagingCA sets the staging server of Let's Encrypt which has a higher
        #   # quota than the production server. However, these certificates are for
        #   # testing purposes only. They are not signed for official use, so browser
        #   # will recognise them as being insecure.
        #   # This will use "https://acme-staging-v02.api.letsencrypt.org/directory"
        #   useStagingCA: false
        #
        #   # additionalDomains can be given to get additional certificates for the given
        #   # domains, e.g. ["www.database.de"].
        #   additionalDomains: []

      # alternativ path to the webfrontend code. if configured the files here
      # overload the included webfrontend files. see fylr.resources for more
      # information on overloading resources.
      path: ""
      # oauth2 client configuration to connect to
      # server. This must match the configuration above.
      oauth2:
        # clientID used to connect to oauth2 server
        clientID: fylr-web-frontend
        # clientSecret must be provided in clear, empty for a public client
        clientSecret: ""
        # Optional setting of the URL used to build the token url which is used
        # for server to server communication to exchange the auth code for a
        # token defaults to fylr.externalURL
        # Needs to be set to the port of fylr.services.api.addr
        internalURL: "http://localhost:8080"

      # The reverse proxy can be used to redirect requests to the api
      # and the backend and also for custom servers behind fylr.
      reverseProxy:
        # The webapp can redirect request to /api and /inspect to the respective
        # backend services fylr.services.api and fylr.services.backend if
        # configured in the reverseProxy.
        #
        # For /api the webapp has a special mode where itself is serving the
        # requests. This saves time during the request as it is not passing the
        # request onto the api server but serving this internally. To activate
        # this mode, the keyword "bind" must be set in reverseProxy.api. This is
        # also the default. These requests will be logged as "webapi".
        api: "bind"

        # The backend serves the /inspect pages and is used to store and
        # retrieve files from file based storage locations. It is recommended to
        # proxy /inspect to the backend server so that users can access /inspect
        # through the regular fylr url and port. When served through the reverse proxy,
        # a root login is required to access.
        backend: "http://localhost:8081"

        # Custom map for reverse proxy endpoints. fylr uses
        # https://pkg.go.dev/net/http/httputil#NewSingleHostReverseProxy. Before
        # the : give a path prefix like /system2 or a domain as //example.com/.
        # After the : give the URL of the existing content, may contain :port.
        # The target can omit scheme and host in which case the scheme / host of
        # the request will be used for the redirection. e.g.
        #   custom:
        #     # show http://localhost:81/system2 at https://externalURL/system2
        #     "/system2": "http://localhost:81"
        #     # you may need to replace localhost if fylr runs in a container
        #
        #     # the next line shows http://1.2.3.4:81/ at https://example.com
        #     "//example.com/": http://1.2.3.4:81/
        #     # you need the https certificat for example.com, e.g. with additionalDomains
        custom: {}

      # http basic auth for all access to the webfrontend, user: password,
      # e.g.
      #   basicAuth:
      #     root: admin
      basicAuth: {}
      # Optional redirect. The requested path & query & hash is matched against
      # the "from" and redirected to "to" using the given statuscode as http
      # status. Variables can be replaced and take the form of "{...}". The
      # variables can contain a-z and A-Z characters and match all characters
      # (non-greedy til the next) given character. Variables at the end match
      # until the end of the URL. e.g.
      #   redirects:
      #     - from: "/easydb?myeasydb4ID={sid}"
      #       to: "/#/detail/{sid}"
      #       statuscode: 301
      redirects: []

      # loginAllowRedirects extends the allow-list of redirect targets beyond
      # paths on this server and same-origin (fylr.externalURL): the /login
      # `redirect` (checked as the OAuth2 callback's state.Redirect) and the
      # `redirect` of /logout and of the login pages under /api/page/. A
      # /logout or login page redirect outside the list goes to "/" instead.
      # Each entry is an absolute URL pattern.
      # The host follows the RFC 6125 wildcard rules used in TLS server
      # certificates: a single "*" is permitted only as the entire leftmost
      # label and matches exactly one label that contains no ".". So
      # "https://*.fylr.dev" matches "https://branch.fylr.dev" but neither
      # "https://a.b.fylr.dev", "https://fylr.dev", nor
      # "https://branch.fylr.dev.evil.com". The scheme must match exactly;
      # the port matches exactly unless the pattern uses ":*" in place of
      # the port, in which case any port on the same host is accepted —
      # including the scheme's default-port form where the URL omits the
      # port entirely (port 80 for http, 443 for https). So
      # "http://localhost:*" allows http://localhost, http://localhost:80,
      # http://localhost:8080 and http://localhost:54321, but never
      # http://localhost.evil.com.
      #
      # The baked-in default config ships with "https://*.web.fylr.dev"
      # and "https://*.web.fylr.io" so programmfabrik-hosted frontend
      # branches can be tested against customer fylrs via the
      # cross-server feature, plus
      # "http://localhost:*" and "https://localhost:*" so frontend
      # developers can point a local dev server at any port. Customer
      # overlays (fylr+: …) interact with the baked-in entries following
      # the standard yaml-merge rules — unsuffixed sequence keys replace,
      # "+" extends, "-" removes:
      #
      #   loginAllowRedirects:   [...]                          # replaces the baked-in list
      #   loginAllowRedirects+:  [...]                          # appends to it
      #   loginAllowRedirects-:  ["http://localhost:*"]         # removes a baked-in entry
      #
      # Matching origins are also trusted for credentialed CORS: they are
      # reflected in Access-Control-Allow-Origin together with
      # Access-Control-Allow-Credentials, like the fylr.externalURL origin
      # and the redirect-URI origins of registered OAuth2 clients. Other
      # origins only get the credential-less "Access-Control-Allow-Origin: *".
      #
      # SCOPE: like frameAncestors below, this list applies INSTANCE-WIDE —
      # the CORS headers of the webapp, api and backend listeners alike
      # honour it, not just the webapp's.
      #
      # Intended for setups where every webOnly frontend is operator-controlled
      # (e.g. per-branch staging hosts that share a central fylr).
      loginAllowRedirects:
        - https://*.web.fylr.dev
        - https://*.web.fylr.io
        - http://localhost:*
        - https://localhost:*
      # loginAllowRedirects:
      #   - https://*.fylr.dev
      #   - http://*.fylr.dev
      #   - http://dev.internal:*

      # frameAncestors extends the origins allowed to embed fylr documents in
      # a frame (iframe) beyond same-origin. With the empty default, every
      # response carries "X-Frame-Options: SAMEORIGIN" and the equivalent
      # "Content-Security-Policy: frame-ancestors 'self'": fylr may frame
      # itself (its login uses same-origin iframes), other sites may not.
      #
      # SCOPE: although the key sits under webapp — next to its sibling
      # loginAllowRedirects, the other browser-policy list — it applies
      # INSTANCE-WIDE, to the webapp, api and backend listeners alike: the
      # api serves browser documents too (/api/page/* login pages, inline
      # file downloads), the backend serves /inspect. Framing policy must
      # be uniform: a portal embedding the webapp also embeds the login
      # documents served by the api, so a per-service split would only
      # create broken states.
      #
      # Each entry is a CSP source of the form scheme://host[:port]; the
      # leftmost host label may be "*" (matches one subdomain label) and the
      # port may be "*" (matches any port). Entries are added to the
      # frame-ancestors list, and X-Frame-Options is then omitted — it cannot
      # express an allow-list, and every current browser prefers
      # frame-ancestors anyway.
      #
      # Note browsers validate the WHOLE ancestor chain: when a portal embeds
      # fylr cross-origin, even fylr's own internal same-origin iframes see
      # the portal as an ancestor. So listing the portal origin here is
      # required (and sufficient) for fylr to work inside its iframe,
      # including the login.
      frameAncestors: []
      # frameAncestors:
      #   - https://portal.example.com
      #   - https://*.portal-customers.example

    # service execserver executes binaries and used by FYLR
    # to generate previews, execute plugins and to get metadata
    # of files.
    execserver:
      # addr of the execserver listener
      # if omitted no server is started
      addr: :8083

      # Mandatory path to a directory the execserver - can work in. The
      # execserver will create a sub-directory per job and leave the space to
      # the worker. After the work is done, the sub-directory is removed. At
      # startup directories cache, job, plugin are deleted. Make sure that these
      # directories do not get deleted by the OS or other processes. The
      # subdirectories get cleaned by a built-in janitor process.

      # Defaults to fylr.tempDir
      tempDir: ""

      # jobRemovalPolicy can be "none", "done", "all". "none" never removes job
      # files after the job ran. However, these files are removed by the
      # janitor. "done" removes succesful jobs and leaves errornous job files
      # for inspection. "all" removes all job files after they ran. Defaults to
      # "done".
      jobRemovalPolicy: "done"

      # janitorFileAge sets the age for files before they are removed. https://pkg.go.dev/time#ParseDuration
      # is used to parse this value. Minimum duration is one minute. Defaults to "24h".
      janitorFileAge: "24h"

      # From 6.35.0, memory supervision derives a shared job budget from 60%
      # of host RAM, or of the memory limit of the execserver's cgroup when
      # that is lower (Linux only). Up to 6.35 only a container's limit
      # counted. From 6.36.0 it is the lowest limit from the execserver's own
      # cgroup up to the root, so a systemd unit's MemoryMax counts as well,
      # and so does the execserver cgroup of the fylr supervisor
      # (execserver_memory_max). A single job may use half that budget, with
      # a minimum ceiling of 512 MiB. The watchdog samples process-group
      # resident memory every second and aborts jobs over their ceiling or to
      # bring the pool back within its budget. Auto-balancing also admits jobs
      # by their learned memory footprint. These limits are automatic; there
      # are no memory configuration keys. Sampling cannot prevent allocations
      # between checks; use a cgroup limit (a container's, a systemd unit's
      # MemoryMax) when an operating-system-enforced memory bound is needed.

      # One pool of slots for every service. A job holds one slot while it
      # runs, however many threads its command uses: the MP4 encode of a
      # video version runs FFmpeg with the threads of its service (see
      # services below) and still holds one slot. The operating system shares the CPUs between
      # the encode and the jobs next to it.
      #
      # The balancer classifies each service light or heavy by its measured
      # runtime, and heavy jobs never take the last fastReserve slots, so
      # short interactive work (metadata, plugins, IIIF) always finds one
      # however busy the conversions are.
      #
      # slots is the size of the pool. 0 is GOMAXPROCS, the number of CPUs
      # the Go runtime may use: the core count on a bare host, the CPU limit
      # inside a container (the cgroup quota, rounded up), or the value of
      # the GOMAXPROCS environment variable when it is set. A slot is a unit
      # of admission, not a core: on a small container, set slots above the
      # limit so short jobs overlap their downloads and uploads instead of
      # waiting on each other. A 2-CPU pod with slots: 6 runs six jobs at
      # once, of which one slot stays reserved for light work.
      slots: 0
      # fastReserve is how many slots only light jobs may take. -1 is a
      # quarter of the pool, at least one; 0 is no reserve. Behind a load
      # balancer with several execservers set it to 0: fylr parks a job on
      # every execserver and takes the first free slot, so the fleet is the
      # headroom and a reserve per pod only idles slots.
      fastReserve: -1
      heavyThreshold: 10s
      unknownShare: 0.5  # pool share for services not measured yet
      # How many jobs one service runs at once is set per service below
      # (maxSlots).

      # Graceful shutdown: on SIGTERM/Ctrl-C running jobs may finish for this
      # long; jobs still running are interrupted with a "stopped, retry
      # later" receipt — clients requeue them instead of reporting failures.
      #
      # The listener answers two health endpoints, and behind a load balancer
      # they must be used for different things:
      #
      #   /readyz   readiness. 200 while this execserver takes work, 503 from
      #             the moment it drains. Point the load balancer (a
      #             Kubernetes readinessProbe) here, so a terminating pod
      #             leaves the endpoints before it exits — otherwise a fylr
      #             still opens fresh connections to it and the jobs it is
      #             granted come straight back as "stopped, retry later".
      #   /healthz  liveness. 200 as long as the process runs, draining
      #             included. A livenessProbe on a draining pod would restart
      #             the container and cut this grace window short.
      #
      # Give the pod a terminationGracePeriodSeconds comfortably above
      # drainTimeoutSec, or the drain is killed halfway through.
      drainTimeoutSec: 20

      # Stall supervision: a job command showing no sign of progress for this
      # long is aborted with a "stalled" receipt. Progress is any of: bytes on
      # stdout/stderr or file transfers, file growth in the job's workdir, or
      # the process group using at least 5% of a CPU core (a silently
      # computing tool counts as alive, a waiting wrapper does not). 0 turns
      # stall supervision off. Recipes override this per exec with the
      # "stallTimeout" duration string: ""/unset keeps this default, "0"
      # turns supervision off for that exec.
      stallTimeoutSec: 600

      # Confine commands with Landlock, so what a job runs reaches only its
      # own work dir, the system, its tools and its plugin, not fylr.yml or
      # other jobs. Cached files are open to the jobs working on them. It needs
      # Linux 5.19, and works in Docker with the default seccomp profile. HOME
      # and TMPDIR of a command point into its work dir, which starts empty;
      # Python packages installed for the user of the execserver (pip
      # --user, ~/.local) stay importable. Java gets the temp dir through
      # JAVA_TOOL_OPTIONS, which every JVM reports on stderr. ImageMagick
      # follows TMPDIR unless its policy.xml sets temporary-path: the
      # execserver warns about that at its start. Every key but ifUnavailable,
      # networkNone and tmpSocket can be set for a service too, under
      # services.<name>.sandbox, and replaces the value here for that service.
      sandbox:
        enabled: true

        # A kernel that cannot do what is configured: "warn" logs it and runs
        # without what it lacks, "fail" refuses to start. Windows and macOS
        # have no Landlock: there the sandbox is always off.
        ifUnavailable: warn

        # TCP of the commands (Linux 6.7), a supervisor's port list still
        # applies on top: "any" leaves it alone, "none" allows none of it,
        # "ports" allows connectPorts, no command can listen on a port. Hosts
        # cannot be told apart, and UDP, so DNS, stays open. A job that is
        # handed a signed url of the fylr backend, where fylr convert reports
        # progress, may connect to the port of that backend under any setting.
        network: any
        # The services that get "none" in place of the network above, unless
        # they set a network of their own: the converters as shipped, which
        # get their files from the execserver.
        networkNone: [xslt, convert, ocr, ffmpeg, inkscape, soffice, pdf2pages, iiif, dot, metadata]
        # The services that run LibreOffice. soffice binds its single-instance
        # socket in /tmp whatever TMPDIR says, and without it does not start.
        # Landlock allows that only together with removing any file of the
        # user beneath /tmp, so only these services get it. Keep fylr.tempDir
        # and the tempDir of the execserver out of /tmp, or a command of these
        # can delete the files of other jobs: the execserver warns at its
        # start. The Docker image sets TMPDIR to /fylr/tmp. A plugin service
        # that converts office files with "fylr convert" needs to be added,
        # with tmpSocket+: [exec].
        tmpSocket: [soffice, pdf2pages, ocr]
        # What "ports" connects to, it does not start without any: a port or
        # a range per entry, from 1 to 65535.
        #
        #   connectPorts: [443]
        #   connectPorts: [80, 443, 5432]
        #   connectPorts:
        #     - 443
        #     - 8000-8100
        #
        # An overlay adds to the list with connectPorts+: [5432].
        connectPorts: []

        # Paths on top of what a job gets anyway, for tools, fonts or mounts
        # elsewhere. Absolute, a file or a dir. A dir covers everything beneath
        # it, there are no exceptions to it. A path that does not exist is
        # skipped, and a path in several lists has the rights of all of them.
        #
        # allowRead can be read:
        #
        #   allowRead:
        #     - /srv/fonts
        #     - /mnt/archive/masters
        #     - /srv/profiles/printer.icc
        #
        # allowWrite can be read and written, not executed:
        #
        #   allowWrite:
        #     - /mnt/exports
        #
        # allowExec can be read and executed. /usr, /bin, /sbin, /lib and /opt
        # are open already, and so is the dir of a command's absolute prog:
        #
        #   allowExec:
        #     - /srv/venv
        #     - /home/fylr/bin
        allowRead: []
        allowWrite: []
        allowExec: []

      # The "waitgroups" block and the per-service "waitgroup" keys of
      # versions before 6.35 are reported as deprecated and ignored: the pool
      # above is the one pool, and maxSlots below caps a single service.
      # env can be set for all programs started by the execserver
      # this is overwritten by the env set for the specific command and by the
      # os environment
      env:
        - FYLR_METADATA_BLURHASH=10M
        # overwrite to use a different binary, defaults to "chromium" for the PDF plugin
        # - SERVER_PDF_CHROME=chromium

      # The commands the services run. A job names a command; a name this
      # block does not know is run as it is, which is how the "exec" service
      # runs arbitrary binaries. Every prog is also exported to the commands
      # as FYLR_CMD_<PROG>, which is how "fylr convert" finds its helpers.
      # In a config layered over fylr.default.yml, "commands+:" extends the
      # shipped block and "commands:" replaces it. A command can also carry
      # env, args and a startupCheck, e.g.
      #
      #   commands+:
      #     # ImageMagick's own thread pool competes with the execserver's
      #     # slots; one thread per process keeps the pool honest
      #     convert:
      #       prog: convert
      #       env:
      #         - "OMP_NUM_THREADS=1"
      #       startupCheck:
      #         args:
      #           - "-version"
      #         regex: "Version: ImageMagick 7..*?https://imagemagick.org"
      #     composite:
      #       prog: composite
      #       env:
      #         - "OMP_NUM_THREADS=1"
      #     ffmpeg:
      #       prog: ffmpeg
      #       startupCheck:
      #         args:
      #           - "-version"
      #         regex: "ffmpeg version n?([5-9]|[1-9][0-9])\\."
      commands:
        fylr:
          prog: fylr
        exiftool:
          prog: exiftool
        ffmpeg:
          prog: ffmpeg
        inkscape:
          prog: inkscape
        soffice:
          prog: soffice
        ebook-convert:
          prog: ebook-convert
        ebook-meta:
          prog: ebook-meta
        pdftotext:
          prog: pdftotext
        mutool:
          prog: mutool
        tika:
          prog: tika
        tesseract:
          prog: tesseract
        saxon:
          prog: saxon
        magick:
          prog: magick
        vips:
          prog: vips
        # renders SVG versions
        rsvg-convert:
          prog: rsvg-convert
        ffprobe:
          prog: ffprobe
        ffmpegthumbnailer:
          prog: ffmpegthumbnailer
        node:
          prog: node
        dot:
          prog: dot
        python3:
          prog: python3
        # used by fylr-plugin-example (Tesseract)
        java:
          prog: java

      # What this execserver offers: the services jobs are addressed to.
      # fylr.default.yml ships the complete list; "services+:" adjusts it,
      # "services-:" removes the services named below it, "services:"
      # replaces it, and a "services:" line with nothing below it leaves the
      # execserver without any service, which fylr warns about. A name with
      # nothing behind it under "services+:" removes nothing: the service
      # stays, without its shipped settings.
      # fylr sends a job only to execservers that announce its service, so
      # this block is also how work is routed: an execserver meant for video
      # alone lists nothing but ffmpeg, and the execserver next to fylr
      # removes ffmpeg ("services-:" with "ffmpeg:" below it).
      services:
        # maxSlots caps how many jobs of a service run at once, 0 is no cap
        # beyond the pool.
        #
        # threads is the thread count of a service's jobs, handed to every
        # command it runs as FYLR_CONVERT_THREADS, the environment of
        # fylr convert --threads, which runs its MP4 encodes with it. 0 is
        # every CPU (as for slots: 0), N is N threads, -N every CPU but N,
        # N% that share of the CPUs and -N% every CPU but that share, at
        # least one. The count is fixed, whatever else runs.
        #
        # ffmpeg as shipped runs two encodes at a time, each on every CPU,
        # and has the operating system share the CPUs with the jobs next to
        # them. One encode at a time on every CPU, so each video is done
        # sooner and the others wait: maxSlots: 1. Two at a time, half the
        # CPUs each: threads: 50%.
        ffmpeg:
          maxSlots: 2
          threads: 0
        # sandbox changes the block above for one service, key by key. A value
        # replaces the one above, a list is not added to it. An entry here
        # replaces the shipped service as a whole; networkNone above goes by
        # the name of the service and still applies.
        #
        # Plugin jobs tied to the ports they need:
        #
        #   exec:
        #     sandbox:
        #       network: ports
        #       connectPorts: [80, 443]
        #
        # Paths for one service:
        #
        #   python3:
        #     sandbox:
        #       network: any
        #       allowRead:
        #         - /mnt/archive/masters
        #       allowWrite:
        #         - /mnt/exports
        #
        # One service out of the sandbox, or with "enabled: false" in the block
        # above, the only one in it:
        #
        #   soffice:
        #     sandbox:
        #       enabled: false
        #
        #   soffice:
        #     sandbox:
        #       enabled: true
        #
        # every other service: no cap beyond the pool
        exec: { sandbox: { network: any } }
        node: { sandbox: { network: any } }
        python3: { sandbox: { network: any } }
        xslt: {}
        convert: {}
        ocr: {}
        inkscape: {}
        soffice: {}
        pdf2pages: {}
        iiif: {}
        dot: {}
        metadata: {}
```
{% endcode %}
