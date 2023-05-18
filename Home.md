Welcome to the nettsidetest wiki!

# Mange lenker
[Issue](Issue)  
[Multiside](Multiside)  
		   
- https://github.com/microsoft/terminal/blob/main/doc/terminal-v2-roadmap.md?plain=1
- https://docs.github.com/en/repositories/working-with-files/using-files/navigating-code-on-github
- https://docs.github.com/en/get-started/using-github/keyboard-shortcuts#navigating-within-code-files
* A https://docs.github.com/en/get-started/using-github/keyboard-shortcuts
* https://docs.github.com/en/get-started/using-github/keyboard-shortcuts#projects
- https://github.com/github-linguist/linguist
- https://github.com/github-linguist/linguist/blob/master/lib/linguist/languages.yml
+ B https://github.com/github-linguist/linguist/blob/master/lib/linguist/heuristics.yml
- https://github.com/github-linguist/linguist/blob/master/lib/linguist/shebang.rb
- https://github.com/github-linguist/linguist/blob/master/lib/linguist/popular.yml
+ C https://github.com/github-linguist/linguist/blob/master/samples/reStructuredText/HACKING.rst.txt
+ https://github.com/github-linguist/linguist/blob/master/samples/reStructuredText/HACKING.rst.txt
+ C http://docs.scipy.org/doc/numpy/dev/gitwash/index.html
- https://github.com/github-linguist/linguist/blob/master/.editorconfig
- https://github.com/features/actions

ProTip! Add .patch or .diff to the end of URLs for Git’s plaintext views.  
        >     is:pr is:open updated:>2023-05-15  
ProTip! no:milestone will show everything without a milestone.   
ProTip! Updated in the last three days: updated:>2023-05-15.  

CodeQL supports both compiled and interpreted languages, and can find vulnerabilities and errors in code that's written in the supported languages.</p>
<!-- If you update the list of supported languages for CodeQL, update docs-internal/content/get-started/learning-about-github/github-language-support.md to reflect the changes. -->

    C/C++
    C#
    Go
    Java/Kotlin
    JavaScript/TypeScript
    Python
    Ruby


1. https://icu.unicode.org/
1. https://github.dev/kvapehe/kvastjerne/blob/main/scripts/batch01
1. https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages
1. https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions
1. https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions
1.     x-github-client://openRepo/https://github.com/kvapehe/nettsidetest?branch=main
1. https://patch-diff.githubusercontent.com/raw/kvapehe/nettsidetest/pull/1.patch
1. https://patch-diff.githubusercontent.com/raw/kvapehe/nettsidetest/pull/1.diff
1. https://patch-diff.githubusercontent.com/raw/kvapehe/nettsidetest/pull/1.diff
1. https://github.dev/kvapehe/nettsidetest/blob/67077390ae956d6b38809c01d13d4b670970fee8/docs/favicon
1. https://github.com/kvapehe/nettsidetest/blob/67077390ae956d6b38809c01d13d4b670970fee8/docs/favicon
1. https://github.com/kvapehe/nettsidetest/blob/67077390ae956d6b38809c01d13d4b670970fee8/docs/favicon
1. https://github.com/kvapehe/nettsidetest/blob/nettside/docs/favicon
1. https://kvapehe.github.io/nettsidetest/
1. https://github.com/kvapehe/nettsidetest/deployments
1. https://github.com/kvapehe/nettsidetest.wiki.git

kvapehe/nettsidetest/docs/favicon
docs/favicon

samples/reStructuredText/HACKING.rst.txt  
https://github.com/github/docs/blob/main/contributing/images/table-of-contents.png  
https://github.com/github/docs/blob/main/content/get-started/using-github/keyboard-shortcuts.md  
                  https://docs.github.com/en    /get-started/using-github/keyboard-shortcuts  

### json
Use JSON instead of YAML for deserialization if Yajl is not available. (

### [`bootstrap`](bootstrap)
### [`update-internal-links.js`](update-internal-links.js)
`npm install`
---
[Scripts to Rule Them All](https://githubengineering.com/scripts-to-rule-them-all/) pattern:  
                           https://githubengineering.com/scripts-to-rule-them-all/  

Code navigation uses the open source tree-sitter library. The following languages and navigation strategies are supported.
Language	Search-based code navigation	Precise code navigation

* C#	
* CodeQL	
* Elixir	
* Go	
* Java	
* JavaScript	
* PHP	
* Python	
* Ruby	
* Rust	
* TypeScript	

`<kbd>`

#!/usr/bin/env node

// [start-readme]
//
// Flatten all the commits in the current branch into a single anonymized @Octomerger commit
//
// Usage: script/anonymize-branch.js <new-commit-message> [base-branch]
// Example: script/anonymize-branch.js "nothing to see here"
// If the optional [base-branch] argument is omitted, it will default to `main`
//
// [end-readme]

git info
https://github.com/github/docs/blob/main/script/purge-fastly
https://github.com/github/docs/blob/main/script/anonymize-branch.js

#!/usr/bin/env bash

# [start-readme]
#
# Installs/updates all dependencies necessary for the docs environment. Equivalent of `npm install`.
#
# [end-readme]

source script/check-for-node

npm install

if which node 2>/dev/null; then
  echo "✔ Node.js is installed."
else
  echo "✘ Node.js is not installed"
  echo "Visit nodejs.org to download the latest LTS installer"
  exit 1
fi

Our application is in Node, Express, React, & Next. We are using a "subject folder" pattern. Each folder represents a major capability of the docs.github.com. To learn more about each subject, check the README.md file in the folder.

`
# Linguist

[![Actions Status](https://github.com/github/linguist/workflows/Run%20Tests/badge.svg)](https://github.com/github/linguist/actions)

This library is used on GitHub.com to detect blob languages, ignore binary or vendored files, suppress generated files in diffs, and generate language breakdown graphs.

## Documentation

- [How Linguist works](/docs/how-linguist-works.md)
- [Change Linguist's behaviour with overrides](/docs/overrides.md)
- [Troubleshooting](/docs/troubleshooting.md)
- [Contributing guidelines](CONTRIBUTING.md)

## Installation

Install the gem:

```bash
gem install github-linguist
```

### Dependencies

Linguist is a Ruby library so you will need a recent version of Ruby installed.
There are known problems with the macOS/Xcode supplied version of Ruby that causes problems installing some of the dependencies.
Accordingly, we highly recommend you install a version of Ruby using Homebrew, `rbenv`, `rvm`, `ruby-build`, `asdf` or other packaging system, before attempting to install Linguist and the dependencies.

Linguist uses [`charlock_holmes`](https://github.com/brianmario/charlock_holmes) for character encoding and [`rugged`](https://github.com/libgit2/rugged) for libgit2 bindings for Ruby.
These components have their own dependencies.

Linguist uses charlock_holmes for character encoding and rugged for libgit2 bindings for Ruby. These components have their own dependencies.

    charlock_holmes
        cmake
        pkg-config
        ICU
        zlib
    rugged
        libcurl
        OpenSSL


[ ! [Actions Status]
Bilde (https://github.com/github/linguist/workflows/Run%20Tests/badge.svg)]
      (https://github.com/github/linguist/actions)
```console
$
```
```gitattributes
```



Merging via command line

If you do not want to use the merge button or an automatic merge cannot be performed, you can perform a manual merge on the command line. However, the following steps are not applicable if the base branch is protected.

1. Step 1: Clone the repository or update your local repository with the latest changes.
    * git pull origin nettside

1. Step 2: Switch to the base branch of the pull request.
    * git checkout nettside
1. Step 3: Merge the head branch into the base branch.
    * git merge main
1. Step 4: Push the changes.
    * git push -u origin nettside












		   