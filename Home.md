## About Leaklog

Leaklog is a leakage control system based on Regulation (EU) 2024/573.
It logs findings and parameters of leakage checks, shows a history of the
development of parameters, compares them with nominal ones and calculates
the percentage of leakage.

## Documentation

* [[English|Documentation]]
* [Slovak](wiki/Dokumenta%CC%81cia)

## Installation

Binaries are available for **macOS** and **Windows** on
[GitHub][GH].

[GH]: http://github.com/szchkt/leaklog/releases

To build Leaklog from source, you will need Qt 6 or a newer,
compatible version.

Translations are compiled automatically with `lrelease` and embedded in the
application during the build.

If you're running macOS, use:

	qmake -spec macx-clang -config release

Otherwise, the following will do:

	qmake -config release

And finally:

	make
