[Apache Buildr](http://buildr.apache.org) is a ruby based build and automation tool. While local development
tends to occur within the `Intellij IDEA` IDE, Buildr is used to automate the build outside of the IDE. Buildr
is also used to download project dependencies, generate IDE project files and many other local automation tasks.

There is a pdf guide available for Buildr at [http://buildr.apache.org/buildr.pdf](http://buildr.apache.org/buildr.pdf)
and you can list the tasks that are available in a specific project using:

    $ bundle exec buildr -T

You can restrict the list of tasks to those that begin with a prefix such as `dbt` via:

    $ bundle exec buildr -T akasha

However for some of the addons the only place to find documentation is to look at the code. The easiest way to
view this is using the github web interface such as [https://github.com/realityforge/buildr/tree/master/addon/buildr](https://github.com/realityforge/buildr/tree/master/addon/buildr).

Below are some simple instructions designed to get you started that include the idiosyncrasies of the Akasha
projects.

## Setting up IntelliJ IDEA project files

To generate IntelliJ IDEA project files you can run the following command. It will download all the required artifacts and generate
appropriate ipr and iml files:

    $ bundle exec buildr artifacts:sources idea

## How-to Build

To build without running tests you run the following command:

    $ bundle exec buildr clean package TEST=no

Sometimes you want to generate just the parser from the command-line and perform all other operations from within the IDE.
The command to use in this scenario is:

    $ bundle exec buildr akasha:webtack:webidl-parser:antlr

## Bash completion

Bash completion can be added through http://github.com/jcosmo/buildr-bash-completion
