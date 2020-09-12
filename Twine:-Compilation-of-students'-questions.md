# How do I make an image blurry?

The best option is to use CSS. You can use the blurr() function. Read more about it here: https://developer.mozilla.org/en-US/docs/Web/CSS/filter-function/blur

More information about animations using CSS:https://www.w3schools.com/css/css3_animations.asp

***
# How can I alter the text of a passage with a list?

If you want to randomly alter parts of your text, you could use the function either() that picks random elements out of a list:
`<<set $furniture to either("porch swing", "outdoor sofa", "wicker chair", "front stoop")>>`
Then call the `$furniture` value for a random pick from your list

There are other ways of doing this with arrays!

***
# How do I select a single passage and apply styling to it only?

There are specific selectors for passages on Sugarcube. From the documentation:

_Passage Names
Passage names have passage- prepended to their converted forms and are converted both into IDs and classes depending on how the passage is used—an ID for the active passage, classes for included (via <<include>>) passages._

For example, if the passage name was Gone fishin', then:

When the active passage, it would become the ID passage-gone-fishin (selector: #passage-gone-fishin).
When included, it would become the class passage-gone-fishin (selector: .passage-gone-fishin)._

Read more at the documentation 
http://www.motoslave.net/sugarcu:be/2/docs/#css

***
#
