===

Created on [codepen](http://codepen.io/Moroshan/pen/JEXJZx)

_I didn't use any libraries or frameworks._ Only pure javascript, CSS and HTML of course too. 

**Here is my HTML** 

```html
<div id="calculator">
  
  <div id="totalAndButtons"> 
   
  <div id="total">
       <div id="equation">0</div>
      <button id="clear">x</button>  
  </div>     
    
    <div id="buttons">
        <button class="operators" id="clearAll">C</button>   
        <button class="operators">(</button>
        <button class="operators">)</button>
        <button class="operators">÷</button>

        <button class="number">7</button>
        <button class="number">8</button>
        <button class="number">9</button>
        <button class="operators">&times</button>

        <button class="number">4</button>
        <button class="number">5</button>
        <button class="number">6</button>
        <button class="operators">-</button>

        <button class="number">1</button>
        <button class="number">2</button>
        <button class="number">3</button>
        <button class="operators">+</button>

        <button class="number">.</button>
        <button class="number">0</button>
        <button class="operators" id="equal">=</button>
     </div>
  </div>
</div>

<footer id="footer" > 
    Made with &#10084; by <a href="https://www.linkedin.com/in/vlad-moroshan-266229129?trk=nav_responsive_tab_profile" target="_blank"> Vlad Moroshan </a> 
</footer>

```

I didn't put the CSS code. You can look in the files if you want.

===

I tried to anticipate any issue that can take place. And I didn't want to write redundant lines of code. So I started with declarations variables and added eventListener to every button. First of all, I have freedom to choose which way to do this.

Below example as many people add EventListener;

## Example isn't good code
> The reason this approach isn't great is because each child element has an event listener associated with it. This goes back to our efficiency argument where this approach unnecessarily wastes memory.
 
```javascript
var theParent = document.querySelector("#theDude");
 
for (var i = 0; i < theParent.children.length; i++) {
    var childElement = theParent.children[i];
    childElement.addEventListener('click', doSomething, false);
}
 
function doSomething(e) {
    var clickedItem = e.target.id;
    alert("Hello " + clickedItem);
}
```
===

I used **eval()** in count up an equation. I know eval is evil. But for this occasion, it is a blessing. If you choose to work only with functions and get rid of eval() I certain your code will be mush more then my 80 lines. And more likely have more bugs. Construction **try{}**  and **catch {}** was handy. Also, I have to deal with javascript issues like floating point number precisions, like 0.1*0.1 and others. I enjoyed working on this project.    

 Comments help you understand what I did and why. 

```javascript

var operators = ['-', '+', '×', '÷'],        
    decimalCheck = false,
    equation = document.getElementById("equation"),
    allButtons = document.querySelector("#buttons"); 
    allButtons.addEventListener("click", eventHandler, false); 

function eventHandler(e) {          
      document.getElementById("clear").onclick = function() { //When press x button;    
        equation.innerHTML = equation.innerHTML.slice(0,-1);
        if(equation.innerHTML.length < 1) clear();
    }      
   
   if(e.target !== e.currentTarget) {
         function clear() { //Add "0" to the screen...;
           equation.innerHTML = "0"; 
           equation.style.fontSize = "40px";           
           decimalCheck = false;          
         };  
     
        function checkLength(displayLength) {
        if(displayLength > 11) { // if long equation make font smaller;
             equation.style.fontSize = "20px";
           }
           if(displayLength > 22) { //clear display and make font bigger;
             clear();
             equation.style.fontSize = "40px";             
           }  
        }
     
         var inputVal = e.target.innerHTML; //get button value;
        checkLength(equation.innerHTML.length); // every time when was pressed button              
              
         if(equation.innerHTML == "0" && e.target.innerHTML !=="." ){         
          equation.innerHTML = ""; //If press ".", "0" remaining, otherwise "0" remove;      
        }          
     
         if(inputVal == "C") {// invocation funct when "C" button press 
           clear();
         }

         else if(inputVal == "=") {
           try { //Here is all count up. RegExp for divide and multiply
             var result = eval(equation.innerHTML.replace(/×/g, '*').replace(/÷/g, '/'));
                    
             if(!(/[a-zA-Z]$/.test(result))){ //force major situation(infinity, undefined etc.);               
               equation.innerHTML = Math.round(result * 100)/100; //deal with floating point number precision;
               checkLength(equation.innerHTML.length);
             } else {
             clear();
             decimalCheck = false;
             }
           } catch (e) {    
             clear();
           }        
         }
          
         else if(operators.indexOf(inputVal) > -1) {                      
           var lastChar = equation.innerHTML[equation.innerHTML.length - 1];
           
           	if(equation.innerHTML != '' && operators.indexOf(lastChar) ==-1) 
            equation.innerHTML += inputVal;
            // add "-" to the clean screen
            if(equation.innerHTML == '' && inputVal == '-') equation.innerHTML += inputVal; 
			  
           if(operators.indexOf(lastChar) > -1 && equation.innerHTML.length > 1) {
             equation.innerHTML = equation.innerHTML.replace(/.$/, inputVal);//if ".+-/*" pressed twice, 
           } // replace last chart
           decimalCheck = false;
         }
      
         else if(inputVal == '.') {
           if(!decimalCheck) { //prevent from add dot more then once;
             equation.innerHTML += inputVal;
             decimalCheck = true;
           }
         }
     
         else {
           equation.innerHTML += inputVal;
         }
   }
  e.preventDefault();    
} 

```
