## heading



## Arrow functions
Ik gebruik veelal arrow functions, dit houdt in dat ik bijv m'n code gerefactored heb van basically:

```js
module.exports = async function (variable) {
  try {
    return cleanColors = await getData() // wait for data
      .then(function(data) {
        return filterData(data, variable) // filter usable data
      })
      .then(function(data) {
        return removeWhitespace(data, variable) // remove whitespace
      })
      .then(function(trimmed) {
        return addHash(trimmed, variable) // add hashtag
      })
      .then(function(withHash) {
        return wordToHex(withHash, variable) // convert text to hex
      })
      .then(function(allColors) {
        return rgbToHex(allColors, variable) // convert rgb to hex
      })
      .then(function(cleanHex) {
        return toUpperCase(cleanHex, variable) // make uppercase
      })
  } catch (err) {
    console.error(err)
  }
}
```

naar:

```js
module.exports = async (variable) => {
  try {
    return cleanColors = await getData(questionnaire, variable) // wait for data
      .then(data => removeWhitespace(data, variable)) // remove whitespace
      .then(trimmed => addHash(trimmed, variable)) // add hashtag
      .then(withHash => wordToHex(withHash, variable)) // convert text to hex
      .then(allColors => rgbToHex(allColors, variable)) // convert rgb to hex
      .then(cleanHEX => toUpperCase(cleanHEX, variable)) // make uppercase
  } catch (err) {
    console.error(err)
  }
}
```