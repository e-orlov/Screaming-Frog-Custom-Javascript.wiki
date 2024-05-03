<html>
<body>
<!--StartFragment--><div id="main" style="color: rgb(77, 78, 83); font-family: sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"<section class="privacy-note" style="display: block; background-color: rgb(240, 240, 240); padding: 20px; border-bottom: 1px solid rgb(204, 204, 204); margin-right: 30px; border-radius: 10px; margin-bottom: 20px;"><h2 style="font-weight: 700; margin: 0px 0px 10px; font-size: 30px; letter-spacing: -1px;">Privacy Note</h2><ul style="margin-top: 0px; padding-left: 20px;"><li>'Custom JavaScript Snippets' may involve sending data to third party services or APIs (i.e. those using ChatGPT). You are responsible for the privacy of all such data.</li><li>Before sharing 'Custom JavaScript Snippets' ensure you remove API keys or other sensitive data.</li><li>© Screaming Frog 2024</li></ul></section><section style="display: block; background-color: rgb(255, 255, 255); padding: 12px 24px; border-bottom: 1px solid rgb(204, 204, 204); margin-right: 30px;"><header style="display: block; padding: 0px 4px;"><h2 style="font-weight: 700; margin: 0px 0px 12px; font-size: 30px; letter-spacing: -1px;"><span class="attribs" style="color: rgb(153, 153, 153);"><span class="type-signature" style="color: rgb(170, 170, 170);"></span></span>Introduction</h2><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;">Custom JavaScript Snippets allow you to run JavaScript code on each URL crawled. You can set a content type filter which will allow the Custom JavaScript Snippet to execute for certain content types only. With Custom JavaScript Snippets you can extract all sorts of useful information from a web page that may not be available in the SEO Spider. You have the ability to save URL content to disk and write to text files on disk. There are 2 types of Snippet; Extraction and Action.</div><h3 style="font-weight: 200; margin: 0px 0px 12px; font-size: 24px; letter-spacing: -0.5px;">Extraction Snippets</h3><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;"><ul><li>Extraction type Snippets return a value or list of values (numbers or strings), and display the values as columns in the Custom JavaScript tab. Each value in a list of values will be mapped across columns in the tab.</li><li>When executing Extraction Snippets, the page will stop loading all resources and start executing the snippet. The SEO Spider will not complete the page crawl until the snippet has completed. Long running Snippets may timeout and the page will fail to be crawled.</li><li>Extraction Snippets also have the ability to download URLs and write to a text file. For example we have a sample Snippet that can download all images from a web page and another sample Snippet that appends all adjectives on a web page to a CSV file.</li></ul></div><h3 style="font-weight: 200; margin: 0px 0px 12px; font-size: 24px; letter-spacing: -0.5px;">Action Snippets</h3><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;"><ul><li>Action type Snippets do not return any data but only perform actions. For example, we have a sample Snippet that scrolls down a web page allowing lazy loaded images to be crawled.</li><li>When executing Action Snippets, the page will continue loading resources while the Action Snippet is executing. You must however give a timeout value in seconds for the Snippet. When the timer expires, the SEO Spider will complete the page crawl.</li></ul></div><h3 style="font-weight: 200; margin: 0px 0px 12px; font-size: 24px; letter-spacing: -0.5px;">Important points to note</h3><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;"><ul><li>You can run multiple Snippets at once. Please be aware that your crawl speed will be affected by the number and type of Snippets that you run.</li><li>If you have multiple Snippets, all of the Action Snippets are performed before the Extraction Snippets.</li><li>If you have multiple Action Snippets with different timeout values, the SEO Spider will use the maximum timeout value of all of the Action Snippets.</li><li>Extraction Snippets stop all page loads so no more requests will happen. Action Snippets don’t have this limitation but you need to set a timeout value.</li><li>Snippets have access to the<span> </span><a href="https://developer.chrome.com/docs/devtools/console/utilities" style="color: rgb(0, 149, 221); text-decoration: none;">Chrome Console Utilities API</a>. This allows Snippets to use methods such as getEventListeners() which are not accessible via regular JavaScript on a web page. See the 'Trigger mouseover events' sample Snippet for an example of this.</li></ul></div><h2 style="font-weight: 700; margin: 0px 0px 12px; font-size: 30px; letter-spacing: -1px;"><span class="attribs" style="color: rgb(153, 153, 153);"><span class="type-signature" style="color: rgb(170, 170, 170);"></span></span>Extraction Snippet API Usage</h2><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;">For Extraction Snippets, you interact with the SEO Spider using the<span> </span><b>seoSpider</b><span> </span>object which is an instance of the SEOSpider class documented below. In the most basic form you use it as follows:<pre class="prettyprint">                        <code style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">
// The SEO Spider will display '1' in a single column
return seoSpider.data(1);

// The SEO Spider will display each number in a separate column
return seoSpider.data([1, 2, 3]);

// The SEO Spider will display 'item1' in a single column
return seoSpider.data("item1");

// The SEO Spider will display each string in a separate column
return seoSpider.data(["item1", "item2");

</code></pre>You can also send back data to the SEO Spider from a Promise. The SEO Spider will wait for the Promise to be fulfilled. This allows you to do asynchronous work like fetch requests before returning data to the SEO Spider. For example:<pre class="prettyprint">                        <code style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">
let promise = new Promise(resolve =&gt; {
    setTimeout(() =&gt; resolve("done!"), 1000);
});

// sends "done!" to the SEO Spider after 1 second
return promise.then(msg =&gt; seoSpider.data(msg));
                        </code>
                    </pre></div><h3 style="font-weight: 200; margin: 0px 0px 12px; font-size: 24px; letter-spacing: -0.5px;">Please Note</h3><div class="class-description" style="font-size: 18.2px; line-height: 25.48px; margin-bottom: 1em; margin-top: 1em;">Note that in all of the above Extraction Snippet examples, even for the Promise example, you MUST call the<span> </span><code style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">'return'</code><span> </span>statement to end function execution. This is because all Snippet code is implicitly wrapped by the SEO Spider in an IIFE (Immediately Invoked Function Expression). This is to avoid JavaScript global namespace clashes when running snippets. If you don't do this, then the SEO Spider will not receive any data.<br><br>The example below shows how your JavaScript Snippet code is implicitly wrapped in an IIFE. It also shows how the seoSpider instance is created for you just before your code is inserted.<pre class="prettyprint">                        <code style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">
(function () {
    // seoSpider object created for use by your snippet
    const seoSpider = new SEOSpider();

    // Your JavaScript Snippet code is inserted here i.e:
    return seoSpider.data("data");
})();</code></pre></div></header><article><div class="container-overview"><dl class="details" style="margin-bottom: 40px; margin-top: 14px; border-left: 2px solid rgb(221, 221, 221);"></dl></div><h3 class="subsection-title" style="font-weight: 700; margin: 0px 0px 12px; font-size: 30px; letter-spacing: -1px;">SEOSpider Methods</h3><div class="description" style="margin-bottom: 1em; margin-top: 1em;">This class provides methods for sending back data to the SEO Spider. Do not call new on this class, an instance is supplied for you called 'seoSpider'.</div><hr><h4 class="name" id="data" style="font-weight: 200; margin: 0px 0px 12px; font-size: 18px; letter-spacing: -0.33px; color: rgb(77, 78, 83); font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;"><span class="type-signature" style="color: rgb(170, 170, 170);"></span>data<span class="signature" style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">(data)</span><span class="type-signature" style="color: rgb(170, 170, 170);"></span></h4><div class="description" style="margin-bottom: 1em; margin-top: 1em;">Pass back the supplied data to the SEO Spider for display in the Custom JavaScript tab. The data parameter can be a string or an number, or a list of strings or numbers. If the data is a list, then each item in the list will be shown in a separate column on the Custom JavaScript tab.</div><h5 style="font-size: 16.8px; font-weight: bold; letter-spacing: -0.01em; margin: 8px 0px 3px;">Parameters:</h5>
Name | Type | Description
-- | -- | --
data | string \| number \| Array.<string> \| Array.<number> | The data passed back to the SEO Spider

<h5 style="font-size: 16.8px; font-weight: bold; letter-spacing: -0.01em; margin: 8px 0px 3px;">Example</h5><pre class="prettyprint"><code style="font-family: Consolas, Monaco, &quot;Andale Mono&quot;, monospace;">return seoSpider.loadScript("your_script_url")
    .then(() =&gt; {
        // The script has now loaded, you can start using it from here

        ... 

        // Return data to the SEO Spider
        return seoSpider.data(your_data)
    })
    .catch(error =&gt; seoSpider.error(error));</code></pre></article></section></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
Custom JavaScript Snippets
Privacy Note
'Custom JavaScript Snippets' may involve sending data to third party services or APIs (i.e. those using ChatGPT). You are responsible for the privacy of all such data.
Before sharing 'Custom JavaScript Snippets' ensure you remove API keys or other sensitive data.
Introduction
Custom JavaScript Snippets allow you to run JavaScript code on each URL crawled. You can set a content type filter which will allow the Custom JavaScript Snippet to execute for certain content types only. With Custom JavaScript Snippets you can extract all sorts of useful information from a web page that may not be available in the SEO Spider. You have the ability to save URL content to disk and write to text files on disk. There are 2 types of Snippet; Extraction and Action.
Extraction Snippets
Extraction type Snippets return a value or list of values (numbers or strings), and display the values as columns in the Custom JavaScript tab. Each value in a list of values will be mapped across columns in the tab.
When executing Extraction Snippets, the page will stop loading all resources and start executing the snippet. The SEO Spider will not complete the page crawl until the snippet has completed. Long running Snippets may timeout and the page will fail to be crawled.
Extraction Snippets also have the ability to download URLs and write to a text file. For example we have a sample Snippet that can download all images from a web page and another sample Snippet that appends all adjectives on a web page to a CSV file.
Action Snippets
Action type Snippets do not return any data but only perform actions. For example, we have a sample Snippet that scrolls down a web page allowing lazy loaded images to be crawled.
When executing Action Snippets, the page will continue loading resources while the Action Snippet is executing. You must however give a timeout value in seconds for the Snippet. When the timer expires, the SEO Spider will complete the page crawl.
Important points to note
You can run multiple Snippets at once. Please be aware that your crawl speed will be affected by the number and type of Snippets that you run.
If you have multiple Snippets, all of the Action Snippets are performed before the Extraction Snippets.
If you have multiple Action Snippets with different timeout values, the SEO Spider will use the maximum timeout value of all of the Action Snippets.
Extraction Snippets stop all page loads so no more requests will happen. Action Snippets don’t have this limitation but you need to set a timeout value.
Snippets have access to the [Chrome Console Utilities API](https://developer.chrome.com/docs/devtools/console/utilities). This allows Snippets to use methods such as getEventListeners() which are not accessible via regular JavaScript on a web page. See the 'Trigger mouseover events' sample Snippet for an example of this.
Extraction Snippet API Usage
For Extraction Snippets, you interact with the SEO Spider using the seoSpider object which is an instance of the SEOSpider class documented below. In the most basic form you use it as follows:
                        
// The SEO Spider will display '1' in a single column
return seoSpider.data(1);

// The SEO Spider will display each number in a separate column
return seoSpider.data([1, 2, 3]);

// The SEO Spider will display 'item1' in a single column
return seoSpider.data("item1");

// The SEO Spider will display each string in a separate column
return seoSpider.data(["item1", "item2");

You can also send back data to the SEO Spider from a Promise. The SEO Spider will wait for the Promise to be fulfilled. This allows you to do asynchronous work like fetch requests before returning data to the SEO Spider. For example:
                        
let promise = new Promise(resolve => {
    setTimeout(() => resolve("done!"), 1000);
});

// sends "done!" to the SEO Spider after 1 second
return promise.then(msg => seoSpider.data(msg));
                        
                    
Please Note
Note that in all of the above Extraction Snippet examples, even for the Promise example, you MUST call the 'return' statement to end function execution. This is because all Snippet code is implicitly wrapped by the SEO Spider in an IIFE (Immediately Invoked Function Expression). This is to avoid JavaScript global namespace clashes when running snippets. If you don't do this, then the SEO Spider will not receive any data.

The example below shows how your JavaScript Snippet code is implicitly wrapped in an IIFE. It also shows how the seoSpider instance is created for you just before your code is inserted.
                        
(function () {
    // seoSpider object created for use by your snippet
    const seoSpider = new SEOSpider();

    // Your JavaScript Snippet code is inserted here i.e:
    return seoSpider.data("data");
})();
SEOSpider Methods
This class provides methods for sending back data to the SEO Spider. Do not call new on this class, an instance is supplied for you called 'seoSpider'.
data(data)
Pass back the supplied data to the SEO Spider for display in the Custom JavaScript tab. The data parameter can be a string or an number, or a list of strings or numbers. If the data is a list, then each item in the list will be shown in a separate column on the Custom JavaScript tab.
Parameters:
Name	Type	Description
data	string | number | Array.<string> | Array.<number>	The data passed back to the SEO Spider
Example
// Get all H1 and H2 headings from page
let headings = Array.from(document.querySelectorAll("h1, h2"))
    .map(heading => heading.textContent.trim());

return seoSpider.data(headings);
error(msg)
Pass back any error messages to the SEO Spider. These messages will appear in a column of the Custom JavaScript tab.
Parameters:
Name	Type	Description
msg	string	The error message to be passed back to the SEO Spider
Example
return functionThatReturnsPromise()
    .then(success => seoSpider.data(success))
    .catch(error => seoSpider.error(error));
} 
saveText(text, saveFilePath, shouldAppend)
Saves the supplied text to saveFilePath
Parameters:
Name	Type	Description
text	string	The text that will be saved
saveFilePath	string	The full path to the file where the text will be saved. Directories will be created for you if they don't exist
shouldAppend	boolean	Set to true if the file should be appended to
Example
return seoSpider.saveText('some text', '/Users/john/file.txt', false);
saveUrls(urls, saveDirPath)
Downloads the supplied list of URLs and saves each of them to the saveDirPath
Parameters:
Name	Type	Description
urls	Array.<string>	The list of URLs that will be downloaded and saved
saveDirPath	string	The full path to the directory where the files will be saved to. Directories will be created for you if they don't exist
Example
return seoSpider.saveUrls(['https://foo.com/bar/image.jpeg'], '/Users/john/');
Note
Each URL supplied in the 'urls' parameter will be saved in a directory structure that follows the URL path. For example, in the above example with a URL of:
'https://foo.com/bar/image.jpeg'
and a 'saveDirPath' of:
'/Users/john/'
Then the URL will be saved into the following folder structure:
'/Users/John/https/foo.com/bar/image.jpeg'
loadScript(src) → {Promise}
Loads external scripts for use by the Snippet. The script loads asynchronously. You write your code inside the 'then' clause as shown in the example below.
Parameters:
Name	Type	Description
src	string	The URL for the library you want to load
Example
return seoSpider.loadScript("your_script_url")
    .then(() => {
        // The script has now loaded, you can start using it from here

        ... 

        // Return data to the SEO Spider
        return seoSpider.data(your_data)
    })
    .catch(error => seoSpider.error(error));