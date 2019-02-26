REPAINT OPTIMIZATION : A true story of position "absolute"
===================


Often we find ourselves in a situation where we have to update the text content or inner html for a given element that will probably have siblings and a parent container element. 

Seems innocent enough with regards to recalculating reflows given that we can use the DOM api textContent for our element to update it's text without causing a reflow, but depending on how the elements are positioned (i.e. relative, absolute, fixed...) we could pay a repaint performance penalty!

----------


Simulated Typical Scenario
-------------

Create a html page with the following code and run it in Google Chrome with your dev tools "Paint Flashing" option selected:


   

     <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <title>Testing repaint peformance</title>
    </head>
    <style>
      .container {
        height: 200px;
      }
      .container:first-of-type > div{
        display: inline-block;
        width: 400px;
        border: 1px solid;
      }
    
      #pText{
        display: inline-block;
        width:190px;
    
      }
      #directSiblingTo-pText
      {
    	border: 1px solid red; 
    	width: 190px; 
    	display: inline-block
      }
      .buttons-container {
        display: inline-block;
        width: 200px;
      }
    
      #btnStartTextReplace {
        color: green;
      }
    
    </style>
    <body>
    <div>
      <div class="container">
        <div>
          <span id="pText">fast text to replace</span>
          <div id="directSiblingTo-pText">
            <p>other randonw crap1</p>
          </div>
        </div>
    
        <div>
          <p>other randonw crap2</p>
        </div>
        <div>
          <p>other randonw crap3</p>
        </div>
      </div>
      <div class="container">
        <div class="buttons-container">
          <input id="btnStartTextReplace" type="button" value="Start Fast">
        </div>
      </div>
    </div>
    <script>
      var btnStartTextReplace = document.getElementById('btnStartTextReplace');
      var btnStopFastTextReplace = document.getElementById('btnStopFastTextReplace');
      var pText = document.getElementById('pText');
      var currentSetTimeout;
      var isTimeOutSet = false;
    
      btnStartTextReplace.onclick = function ()
      {
        if (!isTimeOutSet)
        {
          isTimeOutSet = true;
          replaceText(1000);
        }
      };
    
    
      function replaceText(delayTime)
      {
        pText.textContent = Date.now();
        currentSetTimeout = setTimeout(function ()
        {
          replaceText(delayTime);
        }, delayTime)
      }
    </script>
    </body>
    </html>

> **Note:**

>The parent element with a class of "container" flashes green even though we are only updating the text of a deeply nested paragraph tag!
> 

#### <i class="icon-pencil"></i> Solution

To get around this we need to move our paragraph tag out of the flow of the elements in the parent element containing all our elements (line 52 in this case is our main containing element).
To do this change lines 29 to 32 to read: 

     #pText{
        display: inline-block;
        width:190px;
    	position: absolute;
    
      }
Reload the html page in Google Chrome and turn on your paint flashing in the dev tools.
> **Note:**

>Even though the positioning is all messed up the repaint only flashes the paragrpah tag #pText green compared to previously flashing the entire containing element.
>  This requires some extra CSS to now position all the siblings using position absolute, but at lease we have isolated the repaint to only the element that is being updated.

> **Tip:** Don't worry about creating another layer, the new layer will be dealt with your **GPU** in the **"Composite" part of the browser rendering cycle**, this will be an effortless job for your **GPU**.

Happy coding!
-------------------

