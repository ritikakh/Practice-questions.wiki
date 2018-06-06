Question 4: 
Background
Markdown is a formatting syntax used by many documents (these instructions, for example!) because of it's plain-text simplicity and it's ability to be translated directly into HTML.

Task
Let's write a simple markdown parser function that will take in a single line of markdown and be translated into the appropriate HTML. To keep it simple, we'll support only one feature of markdown in atx syntax: headers.

Headers are designated by (1-6) hashes followed by a space, followed by text. The number of hashes determines the header level of the HTML output.

Examples
# Header will become <h1>Header</h1>
## Header will become <h2>Header</h2>
###### Header will become <h6>Header</h6>

Additional Rules
Header content should only come after the initial hashtag(s) plus a space character.

Invalid headers should just be returned as the markdown that was recieved, no translation necessary.

Spaces before and after both the header content and the hashtag(s) should be ignored in the resulting output.







// Functional Code ----> Passing Tests


function markdownParser (markdown) {
  
  markdown = markdown.trim();
  
  var isValidMarkdown = !!markdown.match(/^#{1,6}\s/);
  
  if (!isValidMarkdown) {
    return markdown;
  }

  var split = markdown.split(" ");
  
  var hashCount = split.shift().match(/#/g).length;
  
  return `<h${hashCount}>${split.join(" ").trim()}</h${hashCount}>`
}


// Test Scripts-----

let assert = require("chai").assert;
describe('Markdown Headers', function() {
  it('basic_valid_cases', function() {
    assert.deepEqual(markdownParser("# header"), "<h1>header</h1>");
    assert.deepEqual(markdownParser("## smaller header"), "<h2>smaller header</h2>");
  });
  it('basic_invalid_cases', function() {
    assert.deepEqual(markdownParser("#Invalid"), "#Invalid");
    assert.deepEqual(markdownParser("#Invalid"), "#Invalid");
  });
  it('basic_seven_invalid_cases', function() {
    assert.deepEqual(markdownParser("####### 7 HashTags"), "####### 7 HashTags");
  });
});