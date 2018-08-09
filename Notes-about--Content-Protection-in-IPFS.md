
Document describing details and research about encrypting videos for delivery to end users via IPFS for Paratii.

# Preface

The intention of Paratii is to offer creators a fair way to earn income for their created videos, by having people pay to watch the said video content on Paratii. That requires a robust system of content protection that would prevent people from accessing and distributing content they haven’t paid for (meaning not having been granted a viewing or distribution license).
The problem with protecting content is to balance the many factors that come into play when dealing with content protection or DRM, so that the viewer gets a fast and smooth user experience while still enabling the creator to protect their content and Intellectual Property.

# DRM Technology requirements

The DRM tech behind Paratii ideally needs to satisfy the following requirements:
- Preventing unauthorized download or viewing of content
- Fingerprinting the downloaded files so that an authorized viewer cannot anonymously distribute them
- Not utilize unique content for each user, in order to keep the advantages of IPFS and P2P delivery of videos

However, we are limited by some real world factors, including:
- Binary fingerprinting (appending unique bytes to a video chunk) is possible but is not immune to re-encoding the file by the end user prior to distribution, which would wipe all metadata
- Inability to visually fingerprint (watermarking the picture and/or audio) the file without re-encoding for each unique watermark and thus creating a unique file for each user

The target of the DRM cannot realistically be to prevent people from “pirating” the content, but to disincentivize users who are not technically competent from simply sharing the IPFS hash of the video, or if they’ve been shared with, downloading an IPFS hash and opening the file in a media player. An additional component of the DRM has to be the legal system which must punish users who distribute the content, either with DMCA or with other legal means.
Potential solutions

| Solution | Pros/Cons | 
|----------|-----------|
| The video is the same for each user, but the playlist is unique to each user and contains an “fake” chunk that consists of an unique identifier for the user.  | This is simple to implement, and would “trick” any auto-downloader to include the chunk in the final output, but if the user re-encoded the video, the fingerprint would be lost. |
| Additionally, an improvement of the previous method: Intentionally corrupting the video container to prevent people from re-encoding easily. |  Even if the user were to download the video, most encoders would present an error when trying to re-encode such a video, while our player could be made to skip the corrupted parts.|
| Encrypted video with a key unique to each video.  | Extremely simple to implement, well supported on devices, smooth UX, but is moderately easy to decrypt for the average user and a leak of the key would allow anyone to watch the video from the official IPFS source, thus removing the ability to takedown the pirated videos with DMCA. |
| Combination of all of the above | |



Unfortunately, it appears that there are no more viable or more secure methods for protection of content other than what was described. The limiting factor is the requirement that the video remain the same for each user thus being able to leverage the IPFS distribution.

My recommendation is to utilize the 3 methods described above in a single solution and to use that, alongside legal means, to disincentivize and dissuade piracy of the content as well as preventing most copying and unauthorized sharing of the videos.
