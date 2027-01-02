# The tests of the language PPL

The tests of [PPL](https://github.com/kogudey/phyre-lang). The commands below expect its repository in the folder beside
this one.

Each file is a small program for one rule of the language, or a few that belong together. The rules
are in `phyre-lang/spec/language.md`, where each has a number such as ‹5.4-2›, and a test names those it
is for. Many tests are wrong programs, since what PPL refuses is as much a part of it as what it does.

    pplc run run.ppl                                        all tests, with the pplc on the PATH
    pplc run run.ppl --pplc ../phyre-lang/pplc unions         one compiler, and only some tests
    pplc run run.ppl --rules ../phyre-lang/spec/language.md   says how many rules have a test
    pplc run run.ppl --rules … --todo                       names the rules without one, and what waits

    pplc run run.ppl --with --release                       builds each with an option of pplc

It has to pass before every release, also with `--with --release` and with `--with --memory=check`.
`without_test.txt` names the rules that need no test, and why. The exit code is 0 when it does.

## How a test is written

The file is in the folder of its section, `s05_expressions` for section 5. The first lines say what
has to happen:

| Line | |
| --- | --- |
| `// rule: 5.4-2 5.4-3` | The rules it is for |
| `// out: text` | A line that the program writes; one for each line |
| `// error 7: text` | It does not compile: a message at line 7 has the text. Every line with an error has to be named |
| `// error x.ppl 7: text` | The same, at line 7 of another file that the test imports |
| `// warning 7: text` | It compiles, with this warning |
| `// panic 7: text` | It stops with this panic at line 7 |
| `// exit: 1`, `// stderr: text` | The exit code, and what standard error has |
| `// todo: what` | Not built yet (`phyre-lang/spec/status.md`). The test has to fail; when it passes, the run says so, and the line goes |

A test is written from the text of the rule and not from what the compiler does. When the two differ,
one of them is wrong, and that is what the tests are for. Texts of messages are given in part only,
so that a message can be worded better.

Files and folders whose names start with `_` are not tests; the tests beside them use them. The tests of
section 14 need the plugins that are installed with `pplc`.

`--pplc` takes any compiler that has the commands `run` and `check` of `pplc`.
