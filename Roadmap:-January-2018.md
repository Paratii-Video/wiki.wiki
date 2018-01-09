# Roadmap for January 2018

* get the embeddable player 2.0 working. --> [[https://github.com/Paratii-Video/paratii-mediaplayer/projects/1]]

* create the uploader [[https://github.com/Paratii-Video/paratii-portal/projects/1]]
   * finish the transcoder v0.0.3 (API/CLI)
   * implement token based spam protection.

Preconditions for both uploader and embeddable player are:

  * release paratii-lib for browser v0.0.1 [--> https://github.com/Paratii-Video/paratii-lib/projects/1]
  * set up `paratii-db` v0.0.1 [--> ...]

## Task highights :-)


- UX for embeddable player 
  - [x] Specifications are here: [[https://github.com/Paratii-Video/paratii-portal/wiki/Player-Specifications]]
  - [x] The design is here: [[https://github.com/Paratii-Video/paratii-mediaplayer/issues/13]]
  - [ ] implement UX for embeddable player 
- UX for portal https://github.com/Paratii-Video/paratii-portal/issues/46
  - [x] Portal Specs: https://github.com/Paratii-Video/paratii-portal/wiki/Portal-Specifications
  - [ ] Create Design
  - [ ] Implement UX style
- Portal functionality:
  - [ ] Portal handles account
  - [ ] Portal can play vids
  - [ ] User can upload in portal:full round trip (upload-transcode-gethash-publish)
  - [ ] add payments (deposit-upload-transcode-publish-pay)
- Paratii-db https://github.com/Paratii-Video/paratii-db
  - [ ] scaffolding
  - [ ] implement basic functionality needed for current sprint (i.e. indexing of all video data)
  - [ ] deploy
- [ ] Sharing
  - [ ] set headers for sharing
  - [ ] oembed

## not part of deliverables but something we should think about:

- Economic incentives/disincentives for uploading (i.e. manage use access to transcoder using tokens)


## not necessarily in scope

* playlists and playlist management
* 