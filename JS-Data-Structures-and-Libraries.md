## Data Structures
The main Data structures for JS Seem to be Arrays, Maps and Sets [1].
* Arrays work like arrays, but also come with declarative-style functions
```js 
fakeArray.forEach(f => Console.log(f)); //prints all the elements of the array 
```
* Maps are fairly standard
```javascript const map = new Map();
map.set("key", "value");
map1.get("key"); //this gets "value"
```
* Sets are also sets. They can be be iterated through in order of insertion, and can only have one of each value.
```js const set = new Set();
mySet1.add(1);
mySet1.has(1); //returns true
mySet1.has(3); //returns false
```

## JSON
JSON is Javascript's main data interchange format. Compared to XML, another widely used format, JSON is much more readable and takes up fewer characters [2]. However JSON's simplicity is a trade-off, as it lacks some of the features of XML such as metadata to help validate data, and a highly standardized schema. 

## Libraries

* D3.js - Provides libraries to aid in visualizing data, This library seems like it would be good for creating fancy infographics for a webpage
* Anime.js - Library for making procedural art and animations in javascript. this seems like another interesting library for adding interesting dynimic elements for a webpage, or judt for creating procedural art in general.
* About a dozen million libraries to facilitate the creation of webpages and apps

### Sources
[1] https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures
[2] https://avato.co/developers/pros-cons-json-vs-xml/