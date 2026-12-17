# Zabbix 7.0 ZCP — Technical Cheatsheet

Quick reference for the configuration parameters, syntax, and commands that show up most often on the ZCP 7.0 exam.

## 1. Key `zabbix_server.conf` Parameters

| Parameter | Purpose | When to tune |
| :--- | :--- | :--- |
| `CacheSize` | Configuration cache (hosts, items, triggers) | `zabbix[rcache,buffer,pfree]` drops below 25% |
| `HistoryCacheSize` | Raw collected values waiting for history syncers | `zabbix[wcache,history,pfree]` drops |
| `HistoryIndexCacheSize` | Index for history cache | High item counts with rapid ingestion |
| `TrendCacheSize` | Hourly trend aggregation cache | `zabbix[wcache,trend,pfree]` drops |
| `ValueCacheSize` | In-memory cache for trigger evaluation | `zabbix[vcache,cache,pfree]` drops or low-memory mode triggers |
| `StartPollers` | Passive synchronous pollers | Poller busy % stays high (>75%) |
| `StartPollersUnreachable` | Retries for unreachable hosts | Avoid blocking normal pollers during outages |
| `StartTrappers` | Active agent, Zabbix sender, and proxy data | Trapper busy % spikes |
| `StartDBSyncers` | Workers writing history to DB | History cache fills up faster than DB writes |
| `StartPreprocessors` | Workers executing preprocessing pipelines | Preprocessing queue grows |
| `Timeout` | Global item check timeout (up to 30s in 7.0, overridable per item) | Slow HTTP/script checks |

## 2. Runtime Control Commands

```bash
# Reload server or proxy configuration cache without restart
zabbix_server -R config_cache_reload
zabbix_proxy -R config_cache_reload

# Increase or decrease log verbosity for a specific process type
zabbix_server -R log_level_increase="history syncer"
zabbix_server -R log_level_decrease="poller"

# Inspect HA cluster status
zabbix_server -R ha_status

# Force immediate execution of an item or LLD rule (from frontend "Execute now" or CLI)
zabbix_server -R diaginfo=historycache
```

## 3. Preprocessing & LLD Notes

- **JSONPath extraction**: `$.items[?(@.status == "active")].name`
- **JavaScript preprocessing**: receives `value` as a string and must `return` a string/number; throwing an error fails the step unless custom on-fail handling is configured.
- **Custom on-fail options**:
  - `Discard value` (silently drop bad sample, item stays supported)
  - `Set value to` (fallback default)
  - `Set error to` (custom error message, item becomes unsupported)
- **Throttling**:
  - `Discard unchanged`: drops identical consecutive values forever
  - `Discard unchanged with heartbeat`: stores value at least once per heartbeat period even if unchanged (better for nodata triggers)
- **LLD order of execution**: Discovery rule collects JSON -> Preprocessing -> LLD macros extracted -> Filters applied -> Overrides applied -> Prototypes instantiated.

## 4. Proxy Groups (Zabbix 7.0)

- **Failover period**: Time a proxy must remain offline before its hosts are reassigned to healthy proxies in the group.
- **Minimum number of proxies**: Threshold below which the proxy group enters a `Degrading` or `Offline` state.
- **Proxy buffer modes (7.0)**: `disk` (legacy), `memory` (fastest, lost on restart), `hybrid` (uses memory first, spills to disk when full or on shutdown).

## 5. Agent Security (`zabbix_agent2.conf`)

```ini
# First match wins; AllowKey MUST precede broader DenyKey
AllowKey=system.run[/usr/local/bin/check_backup.sh]
DenyKey=system.run[*]
DenyKey=vfs.file.contents[/etc/shadow]
```

## 6. Encryption Matrix

- **Passive checks (Server/Proxy -> Agent)**: Agent uses `TLSAccept` (comma-separated allowed modes: `unencrypted,psk,cert`).
- **Active checks (Agent -> Server/Proxy)**: Agent uses `TLSConnect` (single mode: `unencrypted`, `psk`, or `cert`).
- **PSK**: Requires matching `TLSPSKIdentity` and `TLSPSKFile` (hex string, at least 128-bit / 32 hex chars).

## 7. Event Correlation

- **Trigger-based**: Enabled per trigger ("OK event closes: All problems if tag values match"). Fast and scoped to a single trigger.
- **Global correlation**: Configured under *Data collection -> Event correlation*. Matches new events against existing open events across different triggers/hosts using tags, host groups, or old/new event conditions.

## 8. Zabbix 7.0 API (JSON-RPC)

In Zabbix 7.0, authentication uses the HTTP `Authorization: Bearer <token>` header rather than the deprecated `auth` JSON field:

```bash
curl -sS -X POST https://zabbix.example.com/api_jsonrpc.php \
  -H "Content-Type: application/json-rpc" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -d '{"jsonrpc":"2.0","method":"host.get","params":{"output":["hostid","host"]},"id":1}'
```

---

Test these concepts with **[20 free ZCP 7.0 practice questions on PassIT](https://passitstudy.com/en/demo/?cert=zcp_70&tab=exam#demo)**.
