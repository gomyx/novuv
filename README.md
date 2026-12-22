# novuv

Zone file checker: novuv parses a BIND style master file on your laptop and complains before your nameserver does.

## Why bother

Editing a zone by hand goes wrong in small ways. You forget to bump the serial, so secondaries keep serving yesterday's copy. You leave the final dot off a mail exchanger and the server quietly appends your own domain to it. You delegate a subdomain to a host inside that subdomain and forget the address record that lets anyone reach it. Each of these loads without a fatal error, and each shows up later as a support ticket.

## Install

```sh
cargo install --path .
```

The result is one static binary of about 900 KB. There is no daemon and no network traffic: novuv judges the text you give it and nothing else.

## Quick start

```sh
novuv db.example.internal --origin example.internal.
```

If `--origin` is missing, the file must declare `$ORIGIN` itself, otherwise the run stops with `E01 cannot resolve relative names`.

## Comparing two versions

The most useful mode takes the zone as it is deployed and the zone you are about to deploy:

```sh
novuv db.new --against db.live
```

It reports records added, removed and changed, grouped by owner name, then checks that the serial moved forward under RFC 1982 arithmetic. A serial that went from 4294967000 to 12 is accepted, because it wrapped legally. One that went backwards by three is refused.

## Rules

| Code | Meaning |
|---|---|
| E02 | serial did not advance although records differ |
| E03 | delegation needs glue and none is present |
| E04 | MX or NS points at an alias |
| W11 | refresh interval shorter than retry interval |
| W12 | one name has address records with different TTL values |
| W13 | target lacks a trailing dot and resembles a full hostname |

Codes starting with E make the process return 1. Warnings return 0 unless `--strict` is given.

## Silencing a rule

Put a comment on the offending line:

```
mail  IN  MX 10 relay.partner.example  ; novuv:ok W13
```

The marker applies to that line alone. There is intentionally no way to switch a rule off for a whole file, since the next person to edit it would never learn that the check was gone.

## Formatting

`novuv --fmt` rewrites the zone with aligned columns and records sorted by owner, keeping comments attached to the line they preceded. Sorting treats labels from right to left, so `a.lab` and `b.lab` stay together instead of scattering across the alphabet. The SOA record always remains first.

## Running it before reload

A two line wrapper is enough on the primary:

```sh
novuv /etc/bind/db.corp --against /var/backups/db.corp --strict || exit
rndc reload corp.internal
```

Refresh the backup after a successful reload so the next comparison has the right baseline.

## Limits

Records of unknown type written in the generic `TYPE65534 \# 4` form are carried through untouched and unchecked. DNSSEC signatures are not verified. `$GENERATE` directives are expanded up to 65536 records; beyond that novuv gives up with a message instead of eating all your memory.
