# Paratii Recommendation Engine
## Purpose

The goal here is to build a system that recommends videos to users based on their previous watching histories. The information used for this engine may not include the actual contents of the video since building an entire video processing unit within the Paratii system should not be necessary given historical user data involving tags and likes.

In practice, this means recommended playlists and/or videos that follow each video watched, and one or more playlists of recommended videos for the user at his "playlists" homepage.

## Categorizing Users and Videos with K-modes

In this section, we will apply the K-modes algorithm to classify both users and the videos they watch.

### Introduction to K-modes

In the K-modes algorithm, one creates a series of K categories from the labels applied to data. These labels could be thought of as potential questions we could ask about the data to be classified. Like "Is it green?" or "Did she like that video with the cat?" The K-modes algorithm strives to determine K categories with the most common answers to these questions within each category and the most dissimilarity between categories.

[Python implementation here](https://github.com/nicodv/kmodes/tree/master/kmodes)


Each piece of data stores one or more "votes" for each label. For instance, a user would contain a series of labels that correspond to the question "Did you like video X?" and "Did you dislike video X?". A video would have labels of the form "Could this video be tagged as 'T'?", and this label could receive one or more votes by its viewers. For instance, two users could tag the video "cat", and as a piece of data, the video would carry two counts for the label "cat".

#### Categories

Each label in a category stores the sum of all the counts of each piece of data that currently belongs in that category. For instance, a category for video tags might be the tags "funny" and "cat". Then this category's "funny" label stores the sum of all the data placed in that category that contains the label "funny" and the same for "cat". As another example, a category of users would contain a tally of likes for each video rated by users within that category.

#### Dissimilarity

The K-modes algorithm tries to minimize the dissimilarity between elements in the same category. To do this, we need some notion of dissimilarity. This tends to be application specific, but for the purposes of this text, let's talk about two in particular:

- **Dissimilar Users**: Users are represented by their likes and dislikes. Dissimilar users disagree on whether they like or dislike a video. So the dissimilarity metric is the total number of videos the two users in question have rated differently divided by the total number of videos the two users have both rated.

- **Disimilar Videos**: Videos are a represented by a tally of tags. The dissimilarity between two videos can be the number of tallies in tags that the two videos don't have in common divided by the total number of tallies for all tags applied to both videos.

When a new label is applied, we compare all the labels applied to the newly labeled data with the labels used to describe each potential category. If the data still has the least dissimilarity with its current category, nothing changes. However, if it now is best described by a different category, we update the definitions of the category it left and the category it was transferred to so that each of those categories now reflects the lost and gained tallies of the data that was transferred.

#### Applications

We now apply K-modes to the two most important recommendation problems for Paratii:

Recommending a playlist and/or videos similar to the one just watched, and recommending a playlist for a user's "playlists page" with videos that the user should find appealing based on their history.

##### Video Playlists

We first refer to the category the video has been placed in due to K-modes clustering of its tags, and choose videos to play next from that category. Since we already have a notion of dissimilarity, we can create a list of N videos with the least dissimilarity to the one watched within the same category.

##### User Playlists

We first apply K-modes to the user as described above, and select the videos with the highest number of likes minus the highest number of likes minus dislikes by within that cluster. We then knock off all the videos the user has already seen, and we have a neatly curated list of highly rated videos by similar users that the current one hasn't seen. The list can be continuously updated as the user watches videos suggested by it.