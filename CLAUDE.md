# Teays Valley Presbyterian Church website

A one-page site in `index.html`, served by GitHub Pages from `main` at
https://teaysvalleypresby.com/ (the old https://teaysvalleypresby.github.io/ address and
www.teaysvalleypresby.com redirect there). There is no build step. Anything pushed to `main` goes live
in about a minute.

This repo and everything committed to it is public, including this file and old versions of files.
Never commit passwords or private information about people.

## Working with people here

- The people editing this site may not be programmers. Use plain language, keep answers short, and
  handle git for them.
- Before starting, check for uncommitted work, then pull the latest version.
- Show or describe a change, and ask before pushing. After pushing, check the live page.
- If a push is refused, show the error and stop. Never force-push.

## Files and photos

- `scratch/` is where people drop files to look at. Git ignores its contents. Never commit files
  from it, never use `git add -f` on it, and never link to it from the site.
- Don't delete or change the originals in `scratch/` unless asked.
- Photos used on the site go in `images/` (create it if needed). Make a web-sized copy, at most
  1600 pixels wide, with location and other metadata removed, and a short lowercase file name.
  Give each photo useful alt text.
- Before publishing a photo with recognizable people, ask whether they have agreed to it, and for
  children, whether a parent has.

## Leave alone unless Jacob says otherwise

- The domain setup. The `CNAME` file holds `teaysvalleypresby.com` and must stay exactly that;
  deleting or changing it takes the site off the church's address.
- The DNS for teaysvalleypresby.com (at Network Solutions), and above all the church's email: the
  MX and other mail records point to Microsoft Outlook and must not be touched.
- The site is open to search engines. Don't add a `noindex` line.

## Content

- Church news comes from the church's Bluesky account and the video from its YouTube channel. To
  change those, post there rather than editing the page.
- Don't guess facts such as service times, names or dates. Ask.
- Check changes at desktop and phone widths.
