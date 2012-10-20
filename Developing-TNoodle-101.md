Nobody commits directly to cubing/tnoodle. Instead, people fork cubing/tnoodle, commit there, and issue a pull request. (TNoodle makes liberal use of git submodules, which cause all sorts of headaches when forking, more on that later) The rest of this guide assumes you have done that and have opened a bash prompt in your local tnoodle directory.

Back when TNoodle was just my personal project, I decided it would be a good idea to write my own build system from scratch. This was not a good idea. To run TNoodleMakeTools (tmt) you need:

* Python 2.7. tmt will not work with Python3 (although if someone wants to make this happen, I'll be very appreciative).
* JDK 6+. Both java and javac must be in your PATH. `java -version` and `javac -version` should output the same thing.

Some useful `tmt` commands:

* `./tmt graph --descriptions` - A good way to get an overview of what comprises TNoodle, and the dependencies between those things.
* `./tmt make run -p timer` - Compile and run tnt. `make run` is very useful for developing.
* `./tmt make dist -p timer` - This produces a jar file in timer/dist. Sometimes running the jar file behaves differently than doing a `make run`.
* `./tmt make release -p timer` - This is how jar files make their way to https://github.com/cubing/tnoodle/downloads. Don't run this command unless you mean it!
