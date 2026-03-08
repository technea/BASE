# BASE
MATCHING OBJECT
** start of script.js **

function whatIsInAName(arr, source) {
    let keys = Object.keys(source)
    return arr.filter(n => keys.every(key => n[key] === source[key]))
}

console.log(
  whatIsInAName(
    [
      { first: "Romeo", last: "Montague" },
      { first: "Mercutio", last: null },
      { first: "Tybalt", last: "Capulet" }
    ],
    { last: "Capulet" }
  )
)

** end of script.js **

