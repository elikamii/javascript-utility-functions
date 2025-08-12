/**
 * This function takes a string and returns its reversed version.
 * @param {string} str - The input string to be reversed.
 * @returns {string} - The reversed string.
 */
function reverseString(str) {
  // Convert the string into an array of characters.
  const stringArray = str.split('');
  
  // Reverse the array.
  const reversedArray = stringArray.reverse();
  
  // Join the reversed array back into a string.
  const reversedString = reversedArray.join('');
  
  return reversedString;
}

// Example of how to use the function
const originalText = "Hello World";
const reversedText = reverseString(originalText);

console.log(`Original string: ${originalText}`);
console.log(`Reversed string: ${reversedText}`); // Output: "dlroW olleH"
