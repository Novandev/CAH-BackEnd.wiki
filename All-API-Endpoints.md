## Black Cards
- [`GET` /blackcards/all/]
- [`GET` /blackcards/baseSet/]
- [`GET` /blackcards/firstExpansion/]
- [`GET` /blackcards/secondExpansion/]
- [`GET` /blackcards/thirdExpansion/]
- [`GET` /blackcards/fourthExpansion/]
- [`GET` /blackcards/fifthExpansion/]
- [`GET` /blackcards/sixthExpansion/]
- [`GET` /blackcards/greenboxExpansion/]
- [`GET` /blackcards/ninetiesNostalgia/]
- [`GET` /blackcards/fantasyPack/]
- [`GET` /blackcards/foodPack/]
- [`GET` /blackcards/sciencePack/]
- [`GET` /blackcards/worldWideWebPack/]
- [`GET` /blackcards/voteForHillaryPack/]
- [`GET` /blackcards/voteForTrumpPack/]
- [`GET` /blackcards/trumpSurvivalPack/]
- [`GET` /blackcards/holidayPack2012/]
- [`GET` /blackcards/holidayPack2013/]
- [`GET` /blackcards/paxEast2013/]
- [`GET` /blackcards/paxPrime2013/]
- [`GET` /blackcards/paxEast2014/]
- [`GET` /blackcards/paxEast2014PanelPack/]
- [`GET` /blackcards/paxPrime2014PanelPack/]
- [`GET` /blackcards/houseOfCardsAgainstHumanity/]
- [`GET` /blackcards/rejectPack1/]
- [`GET` /blackcards/rejectPack2/]
- [`GET` /blackcards/canadian/]
  
### Black Card response Information

When queried by the URL endpoints above, a set of cards will be returned in the response body in JSON format as an array of JSON objects. Each object in the array includes the following information:

- _id: This is the database assigned ID that a particular black card can be indexed by (Querying not Supported).
- pick: This informs  the other players of how many white cards to pick in response to a question.
- text: This is the text from the black card that asks the other players for answers in card form.
- __v: Not important fro querying.

#### Example Black Card response

`
[
{"_id":"5c5cf20f267aa5720c9af8b4",
"pick":1,
"text":"I may not be much to look at, but I fuck like _."
,"__v":0},
{"_id":"5c5cf20f267aa5720c9af8ac",
"pick":1,
"text":"Congratulations! You have been selected for our summer internship program. While we are unable to offer a salary, we can offer you _."
,"__v":0}
]
`