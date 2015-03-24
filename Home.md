## Quickstart ##

### Local setup ###
Follow these instructions in order to setup your Mac to be able to serve your site locally (i.e. offline).

Ensure that you're on a good internet connection before attempting these steps, as Xcode is a hefty download.

1. [Install Xcode](https://itunes.apple.com/gb/app/xcode/id497799835?mt=12) from the Mac App Store.
2. Install [Homebrew](http://brew.sh) using the following command in Terminal:

    ```shell
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

3. Install [RVM](http://rvm.io) with the latest stable version of [Ruby](https://www.ruby-lang.org) using the following **two** commands in Terminal. Follow the instructions during the install process.

    ```shell
    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -sSL https://get.rvm.io | bash -s stable --ruby
    ```

4. Close and reopen Terminal.

5. Install [Jekyll](http://jekyllrb.com) using the following commands in Terminal:

    ```shell
    gem install jekyll
    gem install jekyll-sitemap
    ```

### Previewing your site locally ###
Once you've setup Jekyll (above), to build and preview the site locally, do the following:

1. Open Terminal
2. Change into your website directory e.g.

    ```shell
    cd ~/Scott\ Webster\ Mountaineering/scottwebster.co.uk
    ```

3. Launch Jekyll to build and automatically refresh and serve your site:

    ```shell
    jekyll serve --config _config.yml,_config-dev.yml --watch
    ```

4. Browse to [http://localhost:4000](http://localhost:4000) to preview your site.
5. When you're finished, simply use `Ctrl + C` in Terminal to quit Jekyll.

## Create new posts ##

1. Copy the post template file `YYYY-MM-DD-blog-post-template.md` from the `_templates` folder to the `_posts` folder.
2. Rename it to something appropriate e.g. `2015-03-01-first-ascent-of-everest-by-canoe.md`
3. Edit the **topmatter** (i.e. the stuff in between the two lines of `---`). Remember to check all the fields. The `categories` field should be a single item such as `blog` or `antarctica` etc.
4. Edit the body content. The template contains a quick reference guide of the most commonly used Markdown elements. You'll want to delete this dummy content before saving.
5. Save, Commit, and Push
