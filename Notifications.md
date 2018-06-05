Question 1:
//var _ = require('underscore');

//Your previous Plain Text content is preserved below:

// Honey by Kehlani
const comments = [
  {timestamp: 0, postId: 1, comment: "All the pretty girls in the world" },
  {timestamp: 1, postId: 2, comment: "But I'm in this space with you" },
  {timestamp: 2, postId: 3, comment: "Colored out the line" },
  {timestamp: 3, postId: 4, comment: "I came to find, my fire was fate with you" },
  {timestamp: 4, postId: 5, comment: "Heartache would stay with you" },
  {timestamp: 5, postId: 2, comment: "Fly great escapes with you" },
  {timestamp: 6, postId: 3, comment: "I countdown to the clock, saw you awake" },
  {timestamp: 7, postId: 3, comment: "Don't walk away, or would you wait for me?" },
  {timestamp: 8, postId: 3, comment: "I go out to the bar, fuck hanging with the stars" },
  {timestamp: 9, postId: 4, comment: "Don't even have a car, but you would wait for me" },
  {timestamp: 10, postId: 4, comment: "All, all, all, all the pretty girls in the world" },
  {timestamp: 11, postId: 4, comment: "But I'm in this space with you" },
  {timestamp: 12, postId: 5, comment: "Colored out the line, I came to find, my fire was fate with you" },
  {timestamp: 13, postId: 5, comment: "My heartache would stay with you, escape with you" },
  {timestamp: 14, postId: 1, comment: "I like my girls just like I like my honey, sweet" },
  {timestamp: 15, postId: 1, comment: "A little selfish, huh" },
  {timestamp: 16, postId: 0, comment: "I like my women like I like my money, green" },
  {timestamp: 17, postId: 2, comment: "A little jealous" },
  {timestamp: 18, postId: 2, comment: "Oh, I'm a beautiful wreck" },
  {timestamp: 19, postId: 2, comment: "A colorful mess, but I'm funny" },
  {timestamp: 20, postId: 1, comment: "Oh, I'm a heartbreak vet" },
  {timestamp: 21, postId: 1, comment: "With a stone-cold neck, I'm so charming, oh, oh" }
]

Desired Output:

/* DESIRED OUTPUT:
   ---------------
  
Format the comments as "notifications", as follows:
- top-level object has postIds as keys
- each postId maps to a list of comments
- comments are sorted by timestamp
- max of two comments per post
- BONUS:
  * somehow indicate the total number of comments in post schema (change if necessary)
  * somehow indicate when the most recent comment was

const notifications = {
  [postId1]: {
    comments: [
      { timestamp: ..., comment: ... }, // most recent comment
      { timestamp: ..., comment: ... }  // display two comments maximum
    ],
    total: 5
  },
  postId2: [
    ...
  ]
}
*/

Answer:

const notifications = comments.reduceRight((acc, currentVal) => {
  if(!acc[currentVal.postId]) { 
  	acc[currentVal.postId] = {
    	comment: [
      		_.omit(currentVal, ['postId'])
      ],
      total: 1
    }
  }
  else {  	
  	if(acc[currentVal.postId].comment.length <= 2) {
  		acc[currentVal.postId].comment.push(_.omit(currentVal, ["postId"]))
    }
    acc[currentVal.postId].total = acc[currentVal.postId].total + 1; 
  }
  return acc;
}, {});


