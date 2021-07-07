# Welcome to the Minigame-Code wiki!
## Code Explained
You'll probably all understand the CSS and HTML part, so I'll explain only the JavaScript part.
1. `var lotto = document.getElementById("lotto");`: The part of code that tests for a HTML element with the id "lotto".
2. `var lottoValue = lotto.value;`: `lotto.value;` refers to the value of the element with the id "lotto".
3. `if(lottoValue = 5610) {
     alert("You Won!");
     return true;
  } 
} alert("Oops! Try Again!");
  return false;`: If `lotto.value` is equal to 5610, execute the `alert()` function saying: "You Won!", otherwise, say "Oops! Try Again!" (I think all this `if` and `else` stuff can be replaced by: `lottoValue == 5610 ? alert("You Won!") : alert("Oops! Try Again!");`.