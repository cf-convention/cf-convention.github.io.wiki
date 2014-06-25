Welcome to the cf-convention.github.io wiki!
Would you like to contribute! Awesome!

correct All of the website pages are in the `cf-convention.github.io` repo 

all the actual cf docs and standard names live in the `cf-documents` repo.
 
The website is using githubs native pages (using jekyll) the cf-doc repo is a submodule under the _include folder so that the site can see and use the pages. This leads to more work, currently to add a cf-document to the website you must

1. update the `cf-document` repo with the new or updated file
2. commit the updated file 
3. push to github
4. then from `cf-convention.github.io` repo under documents do a pull
5. now if you want that to be its own page you must create a template page and include the file
6. add the new template file to git
7. test locally
8. commit changes which will update the site

###Example:
first install jekyll and ruby gem plugin

    sudo apt-get install ruby ruby-gem // for ubuntu
    sudo brew install ruby ruby-gem  // for mac
    gem install jekyll

next update following the above instructions

    cd ~/Projects/cf-convention/cf-document/cf-standard-names/
    vim cf-standard-names-table-26.html
    
Make file corrections

    git commit -am "MBH: adding in updates to cfsn 26"
    git push
    cd ../../cf-convention.github.io/documents
    git pull
    cd ../
    vim 26.md

all Jekyll pages have the same header and this syntax to include a file

    ---
    layout: default
    title: 26
    ---

    {% include documents/cf-standard-names/cf-standard-name-table-26.html %}

Save and close, then test

    jekyll build

If all looks good commit the changes and the site will update

    git commit -am "MBH: add cf-document standard names table 26 to site"
   git push

The logic behind the three repos is that 

* cf-convention.github.io
  * is the website and can be moved and changed independent of the cf-documents
  * not everyone editing the website cares about the actual documents
* cf-documents
  * are the files in which the cf-convention manages and  provides to the community
  * authors and contributors to this documents may not be web developers or care to be
  * this files are displayed through a web front end but are not web pages to say
* repository-cf
  * is the original un-touched svn repo from helene.llnl.gov before it crashed
  * is hanging around as a fall back 
  * seemed safer to convert and save this repo then trash it

###Pros:
* this is all hosted on github
* its a free solution 
* anyone can contribute on some level
* jekyll and github are awesome

###Cons:
* more work
* more confusion
* more communication and team work required  
* its a bit messy having the documents in a separate repo then the website and limits the ways in which they can be included and displayed.  
* we must follow github / jekylls rules

###Possible Solutions
* ditch jekyll and create our own static website  that github hosts
* merge the docs and web repo in to one (may have to ditch jekyll)

I'm not sure I answered your or any questions but hopefull this is helpful.
Agh so in short yes you may have to make two pull request if you update a cf-doc and a cf-web page

Cheers, 