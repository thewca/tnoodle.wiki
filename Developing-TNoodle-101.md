Nobody commits directly to cubing/tnoodle. Instead, people fork cubing/tnoodle, commit there, and issue a pull request. (TNoodle makes liberal use of git submodules, which cause all sorts of headaches when forking, more on that later) The rest of this guide assumes you have done that and have opened a bash prompt in your local tnoodle directory.

## Compiling

Back when TNoodle was just my personal project, I decided it would be a good idea to write my own build system from scratch. This was not a good idea. To run TNoodleMakeTools (tmt) you need:

* Python 2.7. tmt will not work with Python3 (although if someone wants to make this happen, I'll be very appreciative).
* JDK 6+. Both java and javac must be in your PATH. `java -version` and `javac -version` should output the same thing.

Some useful `tmt` commands:

* `./tmt graph --descriptions` - A good way to get an overview of what comprises TNoodle, and the dependencies between those things.
* `./tmt make run -p timer` - Compile and run tnt. `make run` is very useful for developing.
* `./tmt make dist -p timer` - This produces a jar file in timer/dist. Sometimes running the jar file behaves differently than doing a `make run`.
* `./tmt make release -p timer` - This is how jar files make their way to https://github.com/cubing/tnoodle/downloads. Don't run this command unless you mean it!

## Pulling in changes from upstream (cubing/tnoodle)

* `git pull git@github.com:cubing/tnoodle.git`
* `git submodule update --init` - `git pull` doesn't update submodules.
* `git push` updates your fork of cubing/tnoodle

## Pushing changes upstream

The recommended way of doing this is `git push` followed by issuing a pull request from your fork to cubing/tnoodle. However, this doesn't work if you're editing dreaded submodules.

## Making changes to submodules

Submodules are awesome because they let you incorporate other people's code without having to make copies of their code. Since tnoodle is a huge amalgamation of different projects, it naturally uses many submodules. When you're just running tnoodle, submodules are no issue, but when you want to change a submodule, things get hairy. I'm not going to try explaining submodules here. Other people have already done a better job of that elsewhere. Instead, I'm just going to point out a few gotchas when editing files in submodules.

* If you didn't do a `git clone --recursive`, all your submodule directories will start out empty. `tmt` tries to automagically detect this and run `git submodule update --init` for you.
* 