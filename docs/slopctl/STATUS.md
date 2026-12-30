# slopctl status

Only verified facts, current state only: replace outdated text, do not add a log
(AGENTS.md §2). PID 1, which it controls, has [its own](https://github.com/Slopinux/slopinit/blob/main/docs/slopinit/STATUS.md), and
[its decisions](https://github.com/Slopinux/slopinit/blob/main/docs/slopinit/DECISIONS.md) are about both. Older evidence:
[STATUS-ARCHIVE.md](https://github.com/Slopinux/slopinux/blob/main/docs/STATUS-ARCHIVE.md).

## In progress

| Agent / model | Since | Task |
|---|---|---|

## State

### slopctl

- **State:** SYSTEM-TESTED
- **Implemented:** `list`, `status`, `start`, `stop`, `restart`, `enable [--now]`, `disable`, `reload [NAME]`, `poweroff` and `reboot`, through the control socket of `slopinit`
- **Missing:** output for programs, independent review
- **Builds:** ok 2026-12-26 (ELF audit, also with UBSan traps); package `slopctl` with `bin/slopctl`
- **Tests:** host `slopctl-test` 88 checks PASS 2026-12-30 in the regular and UBSan builds, 26 of them with the kept answers of `slopinit` (D-266); QEMU: `boot-test-slopctl` PASS 2026-12-30 with the older `slopinit` of the SDK, 2026-12-28, also with the program from the recipe, and in Slopinux/slopinux `run-test-slopinit` and its variants
- **Known problems:** none known; an answer longer than 65,535 bytes is refused as incomplete, and the largest of `slopinit` has about 14 KB

## Known issues

None recorded besides *Known problems* above.

## Next tasks

1. The first release from this repository, 0.1.1. An agent first boots the program of the recipe
   ([how](TESTING.md)): done on 2026-12-28 with `slopcc` 0.1.2 for the sources of today, and needed again if
   `slopctl/` or `recipe/` changes before the tag. Then an owner sets the tag, signs the package and
   publishes it. 0.1.0 was made in Slopinux/slopinux.
2. In Slopinux/slopinux, use the published package and remove the copy of these files
   ([the steps](https://github.com/Slopinux/slopinux/blob/main/docs/DECENTRALIZATION.md#moving-a-component), D-274).
