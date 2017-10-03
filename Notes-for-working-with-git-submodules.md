# Reminder for git submodules
If we need to update information about submodule, the best way is to remove and add again submodule in your version.

## Remove submodule:
Remove the submodule’s entry in the .gitmodules file.Since lib/billboard is the only submodule in the SampleTheme repository,we can simply remove the file entirely by running `    git rm lib/billboard    `.If lib/billboard isn’t the only submodule, the .gitmodules file will have to be modified by hand. Open it up in vi, or your favorite text editory, and remove the three lines relevant to the submodule being removed. In this case,
 these lines will be removed:

* [submodule “lib/billboard”]
* path = lib/billboard
* url = git@mygithost:billboard

Remove the submodule’s entry in the .git/config. This step isn’t strictly necessary, but it does keep your config file tidy and will help prevent problems in the future.
The submodule’s entry in .git/config will only be present if you’ve run `git submodule init` on the repository. If you haven’t, you can skip this step.In this example,the following lines will be removed:

* [submodule “billboard”]
* url = git@mygithost:billboard


Remove the path created for the submodule. This one is easy. Simply run “git rm –cached [plugin path]“. In this example, I will run `    git rm –cached lib/billboard    `.
As I’ve seen noted elsewhere, do not put a trailing slash as the command will fail. For example, if I run `    git rm –cached lib/billboard/    `,I get an error: “fatal: pathspec ‘lib/billboard/’ did not match any files“.

## ADD submodule:

`    git submodule add -url-    `

### To affect name and path of the submodule:

`    git submodule add --name website -url@website- path/to/website    `

### UPDATE ALL SUBMODULES:

`    git submodule update --recursive    `