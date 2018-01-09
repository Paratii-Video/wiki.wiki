# Roadmap for January 2018

* get the embeddable player 2.0 working. --> [[https://github.com/Paratii-Video/paratii-mediaplayer/projects/1]]

* create the uploader [[https://github.com/Paratii-Video/paratii-portal/projects/1]]
   * finish the transcoder v0.0.3 (API/CLI)
   * implement token based spam protection.

Preconditions for both uploader and embeddable player are:

  * release paratii-lib for browser v0.0.1 [--> https://github.com/Paratii-Video/paratii-lib/projects/1]
  * set up `paratii-db` v0.0.1 [--> ...]

## Task highights :-)

- [x] UX for embeddable player 
  - Specifications are here: [[https://github.com/Paratii-Video/paratii-portal/wiki/Player-Specifications]]
  - The design is here: [[https://github.com/Paratii-Video/paratii-mediaplayer/issues/13]]
- [ ] implement UX for embeddable player 
- [ ] UX for portal [[https://github.com/Paratii-Video/paratii-portal/issues/46]]
- [ ] Implement UX for portal
- [ ] Portal can play vids
- [ ] User can upload in portal
  - [ ] implement flow
  - [ ] implement paratii-lib full round trip (upload-transcode-gethash-publish)
  - [ ] add payments (deposit-upload-transcode-publish-pay)
- [ ] Implement paratii-db
  - [ ] scaffolding
  - [ ] implement basic functionality needed for current sprint (i.e. indexing of all video data)
  - [ ] deploy
- [ ] Sharing
  - [ ] set headers for sharing
  - [ ] ombed

## not necessarily in scope

* playlists 
* 