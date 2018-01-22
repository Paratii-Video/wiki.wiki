# Goals for January 2018

* get the **embeddable player v0.2** working. https://github.com/Paratii-Video/paratii-mediaplayer/projects/1
* make a fist version of the **portal v0.1** that includes upload functionality. https://github.com/Paratii-Video/paratii-portal/projects/1

* release **paratii-lib v0.1**  https://github.com/Paratii-Video/paratii-lib/projects/1
* set up **paratii-db` v0.1** https://github.com/Paratii-Video/paratii-db/projects/1
* have a funcitional **transcoder v0.0.3** (API/CLI) and ipfs infrastructure https://github.com/Paratii-Video/transcoder
* **paratii-contracts v0.x**: https://github.com/Paratii-Video/paratii-contracts

## Task highights :-)

### Portal v0.1

- UX for portal https://github.com/Paratii-Video/paratii-portal/issues/46
  - [x] Portal Specs: https://github.com/Paratii-Video/paratii-portal/wiki/Portal-Specifications
  - [ ] Create Design: 
        - [x] Design for upload tool: https://github.com/Paratii-Video/paratii-portal/issues/60
        - [ ] Design for player: https://github.com/Paratii-Video/paratii-portal/issues/67
        - [x] Design for embeddable player
  - [ ] Implement UX style
- Portal functionality:
  - [ ] Portal handles account
  - [ ] Portal can play vids
  - [ ] User can upload in portal:full round trip (upload-transcode-gethash-publish)
  - [ ] add payments (deposit-upload-transcode-publish-pay)


### Embeddable Player v0.2


 - [x] include `paratii-lib`
 - [ ] wallet management, get video info
 - UX for embeddable player 
    - [x] Specifications are here: [[https://github.com/Paratii-Video/paratii-portal/wiki/Player-Specifications]]
    - [x] The design is here: [[https://github.com/Paratii-Video/paratii-mediaplayer/issues/13]]
    - [ ] implement UX for embeddable player 

### DB

- Paratii-db https://github.com/Paratii-Video/paratii-db
  - [ ] scaffolding
  - [ ] implement basic functionality needed for current sprint (i.e. indexing of all video data)
  - [ ] deploy

## not part of deliverables but something we should think about:

- Economic incentives/disincentives for uploading (i.e. manage use access to transcoder using tokens)


## not necessarily in scope

* playlists and playlist management
* 