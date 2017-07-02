# Study Cards Concept - [issue 457](https://github.com/TCA-Team/TumCampusApp/issues/457)
For every lecture attending students can create study cards containing a question text and an answer text representing a front and a back side of a classical paper study card. Optionally a card can contain an image on the front and or back side. These Cards sorted by the lectures and by custom tags. Using this structure all students can see, the cards, search through them and edit them as well.
After the creation the students can use the cards to learn the content in a quiz style process. First they see the question and can think about it. After they pressed so see the answer they can give feedback whether they knew the answer or not. Furthermore they can give feedback about the content of the card or add a comment.

## [Database Model](https://www.draw.io/?title=Untitled%20Diagram.html#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D0B0SHe_M2hgsaVXM5X0h5ZmNjRzQ%26export%3Ddownload)
[![model](https://docs.google.com/uc?id=0B0SHe_M2hgsaRWFMb2xHSGhsRU0)](https://www.draw.io/?title=Untitled%20Diagram.html#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D0B0SHe_M2hgsaVXM5X0h5ZmNjRzQ%26export%3Ddownload)

this model is a superset of the features which are going to be implemented with this task.

### The model supports
- the [flashcard system](https://en.wikipedia.org/wiki/Flashcard)
- different card types
- cards where question and answer can be shifted (for bi-directional learning e.g. with vocabolary)
- proper card management (every card has a associated lecture and a set of tags)
- the user can configure the duration when a card will return (dependend on the box the card is in)
- tracking of the users answers
- a user can only edit his own cards, but can comment on all cards -> may the creator improves the card then

### Steps
#### simple study cards (_this issue_)
- study cards with type Q|A
- tags
- default boxes
#### further features
- comments/rating
- duplicates
- history
- other study card types
---
## UI Mockups
Here are some first paper mockups - this comment will be updated
### Management
#### Management of Cards
Overview |  Search
:-:|:-:
Overview of boxes and actual queue. The user has to possibility to create a new card, see the statistics, search/filter the cards, see/edit a card, add/delete cards to/from own selection and to start a new quiz |  Search in all cards, filtering is possible here as well
![overview](https://user-images.githubusercontent.com/7165020/27695728-09adcf34-5cf0-11e7-86dc-fbacbda6c511.png) | ![search](https://user-images.githubusercontent.com/7165020/27695727-09a91c00-5cf0-11e7-8955-f8312c670a4a.png)

Delete | Add
:-:|:-:
delete from the user card set (single or multiple) |  add to the user card set (single or multiple)
![delete](https://user-images.githubusercontent.com/7165020/27695730-09b6028a-5cf0-11e7-86a8-61e5abf681c1.png) | ![add](https://user-images.githubusercontent.com/7165020/27695729-09af2fdc-5cf0-11e7-927c-bb2dbdd63c80.png)

#### Filtering of cards
Dialog which is opened when the user presses on one of the filter buttons in the management screens.

Box | Lecture | General
:-:|:-:|:-:
Filter by all cards, all boxes or specific boxes | Filter by all lectures, all lectures or specific lectures | Filter by actual queue, min rating and tags, **TODO** _add filter by creator_
![filter_box](https://user-images.githubusercontent.com/7165020/27697068-89e3c23c-5cf3-11e7-9ccf-ab9981a8aab9.png) | ![filter_lecture](https://user-images.githubusercontent.com/7165020/27697070-89e51c68-5cf3-11e7-884b-2933c1443817.png) | ![filter_general](https://user-images.githubusercontent.com/7165020/27697069-89e40c2e-5cf3-11e7-9bca-c6a8d5b7fd16.png)

#### Add / Edit / View card
this screen is more or less the same in all three modi 
- in view is is not possible to change the card but the creator/owner of this card is shown and comments can be added
- in add and edit all fields can be changed, depending on the selected card type different setting are shown in the middle of the form
- **TODO** _mark card as duplicate of another card_
- **TODO** _edit tags of card_

![img_20170630_114639](https://user-images.githubusercontent.com/7165020/27731048-d3159550-5d8b-11e7-9918-cef313b3553e.jpg)

### Quiz
this is the quiz for the "normal" card type
![img_20170630_115831](https://user-images.githubusercontent.com/7165020/27731053-d4ae02f8-5d8b-11e7-9e93-a5c34c0f4647.jpg)

---
## REST Endpoint specification
**TODO**