# Mixxx 2.6.0 Release Checklist

This process is followed when it is time for a release (after betas and
release candidates).

1. [x] Take care of the known regressions
   https://github.com/mixxxdj/mixxx/labels/regression
   Fix and merge them, or document them in the CHANGELOG? Release Notes.  
1. [x] Update translations
    1.   [x] Push and pull translations for Mixxx as described here:
        [Internationalization](Internationalization)
1. [x] Update files from Git log 
    1. credits in `src/dialog/dlgabout.cpp`
    2. CHANGELOG.md
1. [ ] Release 2.5.x 
1. [x] Prepare a a release announcement news blog post: https://github.com/mixxxdj/website/pull/487
1. [ ] Close the 2.6.0 Milestone 
1. [x] [Take release screenshots](Taking-Release-Screenshots) for press page, blog post, and skin previews in code.
    1.  [x] Deere, LateNight (2 variants), Shade (3 variants), Tango
    2.  [ ] Fullscreen mode with menubar (no system components like taskbar, window decorations etc.)
    3.  [x] Optional: examples from multiple operating systems.
1. [ ] Verify 
    1. [x] the latest version of https://github.com/mixxxdj/manual/tree/2.6 is published to <https://mixxx.org/manual/2.6/>
    2. [x] copyright year and version number in LICENSE
    3. [x] .github/workflows/build.yml and tools/deploy.py
    4. [ ] Check Debian Changelog and PPA destination 
1. [ ] Build release candidates:
    1.  [ ] CMakeLists.txt Update VERSION and MIXXX_VERSION_PRERELEASE
1. [ ] Perform QA testing with all release candidate binaries ([Smoke Testing](Smoke-Testing)) 
    1. [ ] macOS Intel
    2. [ ] macOS ARM
    3. [ ] Ubuntu
    4. [ ] Windows
    5. [ ] AppImage
1. [x] Send out pre-announcement to the DJ press (to ensure, that they have enough time to write articles and record review videos)<br>
    Public press contacts are:
     *   [press@wearecrossfader.co.uk](mailto:press@wearecrossfader.co.uk)
     *   [editor@djtechtools.com](mailto:editor@djtechtools.com)
     *   [info@digitaldjtips.com](mailto:info@digitaldjtips.com)
     *   [phil@digitaldjtips.com](mailto:Phil%20Morse%20%3cphil@digitaldjtips.com%3e)>
     *   [redaktion@remise3.de](mailto:redaktion@remise3.de)
     *   [info@dj-lab.de](mailto:info@dj-lab.de)
     *   https://cdm.link/submit-newswire-article/ [editor@createdigitalmusic.com](mailto:editor@createdigitalmusic.com)
     *   https://djworx.com/contact-djworx/ [contact@djworx.com](mailto:contact@djworx.com)
     *   https://djmag.com/info/editorial [mick.wilson@djmag.com](mick.wilson@djmag.com)
     *   [redaktion@djmag.de](redaktion@djmag.de)
     *   https://mixmag.net/page/contact-mixmag [megan@mixmagmedia.com](megan@mixmagmedia.com) [patrick@mixmagmedia.com](patrick@mixmagmedia.com)
     *   [press@delamar.de](press@delamar.de)
     *   [editors@musictech.net](editors@musictech.net)
     *   [contact@musicradar.com](contact@musicradar.com)
     *   [amazona24@amazona.de](amazona24@amazona.de)
     *   [andre@dj-magazin.de](andre@dj-magazin.de)
     *   [businessproposals@dexxterclark.com](mailto:businessproposals@dexxterclark.com) www.deejayplaza.com
     *   [press@delamar.de](mailto:press@delamar.de)
     *   [ben@magneticmag.com](mailto:ben@magneticmag.com) Ben Lepper @ magneticmag.com
     *   [staff@thedjcoach.com](mailto:staff@thedjcoach.com)
1. [x] Notify distro maintainers so they can get ready and update dependencies.
    * Full list: [Repology Listing](https://repology.org/project/mixxx/versions)
    * Alpine Linux: [achill@achill.org](achill@achill.org)
    * ALT Sisyphus: [lvol@altlinux.org](lvol@altlinux.org)
    * Debian: [freee@debian.org](freee@debian.org), [piem@debian.org](piem@debian.org), [snd@debian.org](snd@debian.org)
    * Fedora: [mixxx-maintainers@fedoraproject.org](mixxx-maintainers@fedoraproject.org)
    * FreeBSD: [acm@freebsd.org](acm@freebsd.org)
    * Gentoo: [proaudio@gentoo.org](proaudio@gentoo.org)
    * KaOS: [demm@kaosx.us](demm@kaosx.us)
    * Nix: [benley@gmail.com](benley@gmail.com), [bernard.fortz@gmail.com](bernard.fortz@gmail.com)
    * openmamba: [silvan@openmamba.org](silvan@openmamba.org)
    * OpenMandriva: [bero@lindev.ch](bero@lindev.ch)
    * Pisi Linux: [suvari@pisilinux.org](suvari@pisilinux.org)
    * Solus: [maddock.evan@vivaldi.net](maddock.evan@vivaldi.net)
    * T2 SDE: [rene@exactco.de](rene@exactco.de)
    * Termux: [termux@github.com](termux@github.com)
    * Void: [orphan@voidlinux.org](orphan@voidlinux.org)  (This may mean the package is orphaned)
1. [ ] Add a git tag with a GPG signature 
    1. [ ] Update CHANGELOG.md and Replace (unreleased) with the current Date and add a commit "Release 2.6.0"
    2. [ ] ```git tag -s 2.6.0 -m "Mixxx 2.6.0"```  (double check identity / email you are using to tag!)
    3. [ ] ```git push --tags upstream 2.6.0```
    4. [ ] This can be done to a commit after it has been pushed or merged
        from the release candidate PR, so wait until you're sure you're ready to tag the
        release commit.
    4. [ ] **Once pushed, a tag is forever. Never delete a tag from a
        remote.**
1. [ ] Verify release binaries are available
    1. [ ] https://downloads.mixxx.org/releases/2.6.0/
    2. [ ] https://launchpad.net/~mixxx/+archive/ubuntu/mixxx  
1. [ ] Release
    1. [ ] Record SHA256sum of all packages in the [Release Checksums
        Google
        Doc](https://docs.google.com/spreadsheets/d/1E5vFa0gKf47P3LMMXpnr3JzsZ7-ENI03IgOkj9lxYQo/edit#gid=0)
        as a backup and record independent of downloads.mixxx.org (for
        forensic purposes).
    2. [ ] Make a release in GitHub (do not do this, before the release announcement is ready to publish, because bots and aggregators are scanning the state change and publish trash release announcements within minutes - just to be the first to report about it)
    3. [ ] Update GitHub issues 
        1.  Create a 2.6.1 milestone 
        2.  Target all 2.6.0 issues that have not been fixed to 2.6.1 (or remove the milestone entirely) 
1. [ ] Manual: Remove the developer version warning https://github.com/mixxxdj/manual/pull/376 and verify it at <https://mixxx.org/manual/2.4/> 
1. [ ] Submit the new version to the Microsoft store
    1. [ ] Add the new features to the [description](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/add-and-edit-store-listing-info?pivots=store-installer-msix#description)
    2. [ ] Upload [screenshots](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/add-and-edit-store-listing-info?pivots=store-installer-msix#screenshots)
    3. [ ] Write a condensed version of the release notes for the [What's new in this version?](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/add-and-edit-store-listing-info?pivots=store-installer-msix#whats-new-in-this-version) section (1500 characters limit)
    4. [ ] Submit the .msi Installer as [app package](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/upload-app-packages?pivots=store-installer-msi-exe) (Note: That the verification process by Microsoft can take up to 3 working days)
1. [ ] Update the website
    1. [ ] Update download page:
        1.  [ ] Do this after posting the announcement forum thread so you
            can link to the announcement
        2.  [ ] hide beta downloads
        3.  [ ] move current release to previous
        4.  [ ] replace current with new links
    2. [ ] Update frontpage / features page / etc.
    3. [ ] Update screenshot downloads on Press page.
    4. [ ] Update credits for contributors to latest release.
    5. [ ] Update <https://mixxx.org/manual/latest> symlink to point to
        2.6.
    7. [ ] Update copyright date here and on the blog
1. [ ] Release announcement:
    1. [ ] Discourse is updated automatically after publishing the blog post and adding the first comment on the website
    2. [ ] Cross-post to Zulip \#announce stream
    3. [ ] Inform the press contacts (that were informed in step 6.) that the final release now happend
    4. [ ] Cross-post to mixxx-devel~~
    5. [ ] Cross-post to Facebook
    6. [ ] Cross-post to Twitter/X
    7. [ ] Cross-post to Mastodon
    8. [ ] Cross-post to Bluesky
    

## Promotion

1.  [ ] Email package maintainers
    1.  [ ] Debian/Ubuntu - <https://packages.debian.org/testing/mixxx>
    2.  [ ] Gentoo
    3.  [ ] Arch - <http://www.archlinux.org/packages/?q=mixxx>
    4.  [ ] Fedora
2.  [ ] E-mail bloggers
3.  [ ] Ask other Mixxx users to post on their blogs
4.  [ ] Send release email to everyone in the "Press Contacts" Google Doc.
5.  [ ] [Update Wikipedia](https://en.wikipedia.org/wiki/Mixxx)
6.  [ ] Update <http://screenshots.debian.net>
7.  [ ] Update software directories
    1.  [ ] ~~Freshmeat~~
        [ ] ~~[Freecode](http://www.freecode.com/projects/mixxx)~~ No longer
        maintained.
    2.  [ ] ~~OhLoh~~ [OpenHub](https://www.openhub.net/p/mixxx)
    3.  [ ] [Macupdate.com](https://www.macupdate.com/app/mac/33059/mixxx)
8.  [ ] Social Media / Forums
    1.  [ ] LinkedIn Connected DJs group
    2.  [ ] Reddit r/Mixxx, r/Beatmatch, r/DJs, r/linuxaudio, r/linux,
    3.  [ ] DJTechTools Forums
    4.  [ ] TranceAddict Forums
    5.  [ ] omgubuntu.co.uk
    6.  [ ] YouTube channels
        1. [ ] Crossfader: https://www.youtube.com/channel/UCM4u0gp8gm99w9MXQ7ZI8Mw
        2. [ ] ~~unfa: https://www.youtube.com/user/unfa00~~ ([stepped down iiuc](https://www.youtube.com/watch?v=GHx6qyQZNjc))
    7.  [ ] librearts.org
9.  [ ] Update [SourceForge](https://sourceforge.net/projects/mixxx/) to
    point people to the newest version

## Post-Release

1.  [ ] Create 2.5 branch in mixxx manual and vcpkg 
2.  [ ] Update `main` README, CMakeList.txt for 2.6
3.  [ ] Remove beta PPA upload in the 2.5 branch from .github/workflow/build.yml
