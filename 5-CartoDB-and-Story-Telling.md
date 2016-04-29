### How to tell stories using CartoDB and Odyssey JS
1. Lets go to <a href="https://cartodb.github.io/odyssey.js//">Odyssey JS</a> 
1. Click on the "Create a story" link on the middle of the page
 <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling1.JPG">
1. Then click on the "Slides" Template
1. Make sure that your url is http:// and not https:// - it won't work properely unless you make this switch.

<img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling2.JPG">

1. You should see this page

<img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling3.JPG">

OK, great. Now for the fun part. This web template is fully functioning. If you want you can tour this site by using the arrows in the left hand "storytour" window.

<img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling4.JPG">

Each story element is attached to markdown coding in the right hand work space. Make a change in the work space and it will automatically be reflected in the main template. Simple as 1, 2, and map!

Lets make a very simple StoryMap that introduces the LA Times Photo Map and highlights an image from the collection.
The first thing we will do is add the LA Times Photo Map to the template. 

If you go back to your CartoDB account, pull up the LA Times Photo Map and then click on "Publish." 

This time copy the code from the CartoDB.JS section:

<img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling5.JPG">

Now go back to the Odyssey.JS template and add the following to the very first section of your work space:

vizjson: followed by the URL from your CartoDB LA Times map in quotes the whole thing should look like this:

vizjson: "https://andyrutkowski.cartodb.com/api/v2/viz/a4520d98-0c06-11e6-8081-0e98b61680bf/viz.json"

<img width=400 src="https://github.com/uclamapshare/cartodb-workshop/blob/master/images/storytelling6.JPG">

Now we need to center the map so you can see your data, which is located mostly in Los Angeles. Using this nifty [Lat Long Finder](http://getlatlon.yohman.com/) drop a pin in the center of Los Angeles and retrieve the lat long coordinates. You will want to copy and paste them in the second section of your workspace, where you see center:

<img width=400 src="https://github.com/uclamapshare/cartodb-workshop/blob/master/images/storytelling7.JPG">

- center: [34.03615966431568, -118.27262878417969]
- zoom: 9
L.marker([37.7620, -122.4385]).actions.addRemove(S.map) 

If you did it right you should have Los Angeles centered and your data on the map:

<img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/storytelling8.JPG">
