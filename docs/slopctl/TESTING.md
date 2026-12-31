# slopctl tests

Shared rules, deadlines and quality gates: [TESTING.md](https://github.com/Slopinux/slopinux/blob/main/docs/TESTING.md).

- `make slopctl-test` (part of `make check`) — the program always uses the socket of PID 1, so this runs its
  source with another one (`tests/slopctl/at-path.c`), on which `tests/slopctl/test_slopctl.py` listens. It
  compares every byte that is sent and printed: the request for each command, with `--now` before and
  after the name; the longest request, and one that is a byte longer; answers of `slopinit` as they were
  sent when the test was written, which every later version must understand (D-266), also those with a reason and with a unit that failed; the wait status in words; an answer in single
  bytes, one of 400 lines, and names that look like its end; answers that begin wrongly; one that ends
  too early, at every byte after the first line, and one that is too long, of which nothing may be printed
  (Slopinux/slopinux#557); an output that cannot be written; no `slopinit`; a socket that
  belongs to somebody else, as for every user but root. After wrong arguments nothing may
  be sent.
- `make slopctl-test-ubsan` (part of `make check`) — the same with UBSan traps.
- `make run-tests` boots Slopinux in QEMU and runs `tests/slopctl/boot.sl`: root starts, restarts, enables,
  disables and stops a service, and each time `slopctl list` must show it. In Slopinux/slopinux
  `make run-test-sdk` runs it.

No suite here runs the program of the recipe: `make release` packages GCC's program and only fetches the
recipe (D-274). **So before a release, build the recipe with the packages that it asks for and run the boot
test with the result**, with `SLOPCC` and `SLOPLIBC` as the `payload` of these packages:

```sh
make release
work=$PWD/build/recipe-boot
source=$work/build/src/slopctl-$(sed -n 's/^RELEASE_VERSION *:= *//p' settings.mk)
mkdir -p "$work/deps" "$source"
ln -s "$SLOPCC" "$work/deps/slopcc"
ln -s "$SLOPLIBC" "$work/deps/sloplibc"
cp --parents LICENSE slopctl/*.c slopinit/include/slopinit.h "$source"
sed "s,/deps/,$work/deps/,g; s,/build/src/,$work/build/src/," build/release/recipe/build.sh |
    DESTDIR=$work sh
cp "$work/bin/slopctl" build/bin/slopctl
make --old-file="$PWD/build/.audit-slopctl" run-tests
make clean
```

`--old-file` makes `make` take that program as it is. Without the `make clean` at the end the next release
would contain it.

## Suites that stay in Slopinux/slopinux

They run it with programs of other components. When the images there are made from packages, they take the
published package, which has no UBSan build (D-249). So none of them sees a change that is made here before its
release: run `run-test-slopinit` there with these files first.

| Suite | Needs |
|---|---|
| `run-test-slopinit` and its variants | `slopinit` and its self-test (D-274) |
| the login, network, graphics, Stage 6 and Stage 10 suites | the images |
| `slopctl-test-slopcc`, `slopctl-test-ubsan-slopcc` | `slopcc` |
