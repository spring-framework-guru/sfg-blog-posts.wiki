# Frequently Asked Questions on Authoring SFG Blog Posts

## IMPORTANT – READ THIS
While authoring blog posts, ensure you **DON’T** click the **Publish** button. Posts should only be published by the internal team after reviews. 
Although Wordpress will keep saving drafts of your post, you can, at any time, click on the Save Draft button to save a draft of the post.

## Common Problems and FAQs
* [How to start a new blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-start-a-new-blog-post)
* [What are the different types of code I can add to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#what-are-the-different-types-of-code-I-can-add-to-a-blog-post)
* [How to add a Code Snippet to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-a-code-snippet-to-a-blog-post)
* [How to add a Code Listing to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-a-code-listing-to-a-blog-post)
* [How to add an Output Snippet to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-an-output-snippet-to-a-blog-post)
* [How to resize the code editor to control the amount of code to display?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-resize-the-code-editor-to-control-the-amount-of-code-to-display)
* [How to add an image to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-an-image-to-a-blog-post)
* [How to add links to external resources?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-links-to-external-resources)
* [How to select categories for a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-select-categories-for-a-blog-post)
* [I could not find relevant categories for my blog post](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#i-could-not-find-relevant-categories-for-my-blog-post)
* [How to highlight inline code in a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-highlight-inline-code-in-a-blog-post)
* [How to add tables to a blog post?](https://github.com/spring-framework-guru/sfg-blog-posts/wiki/SFG-Post-Authoring-FAQs#how-to-add-tables-to-a-blog-post)

#### How to start a new blog post?
To start a new blog post:
1. [Log in](https://springframework.guru/wp-admin/) to WordPress.
2. On the left pane of the WordPress Admin Dashboard, click Posts->Add New. The Add New Post page appears where you can start writing your post.

#### What are the different types of code I can add to a blog post?
There are three types of code that you can use in SFG Blog Posts:

* **Code Snippets**: Small piece of code taken from the code file. For example, a dependency declaration of a pom.xml is a code snippet. 
* **Code Listing**: The complete code listing of a file. For example, the complete pom.xml is a Code Listing. Code Listings are not pasted directly in the WordPress Editor. Instead, you provide the GitHub link of the listing. This is to ensure that any later updates on the code listing get reflected in the blog post.
* **Output Snippets**: Output of applications and tools. For example, console output on running a program, output on the IntelliJ Terminal, and so on. You typically use Output Snippets when you want to highlight a part of the Output instead of adding a screenshot of it. Note that unlike Code Snippets, Output Snippets are not syntax highlighted.

#### How to add a Code Snippet to a blog post?
To add a Code Snippet to a blog post:
1. Click on the WordPress Editor where you want to insert the Code Snippet.
2. Click the **Crayon** button.
3. Paste the code snippet in the **Code** text box.
4. Ensure **Default** is selected in the **Language** drop-down list, accept the other default settings, and click **Add**.
5. Click the **Preview** button to ensure that the code snippet is being displayed as expected.

#### How to add a Code Listing to a blog post?

To add a Code Listing to a blog:
1. Copy the github URL of the file. For example: `https://github.com/spring-framework-guru/sfg-blog-posts/blob/master/pom.xml`.
2. In the URL, change `github.com` to `raw.github.com`.
3. Delete `blob` in the URL.
4. The update URL should be this.
    `https://raw.github.com/spring-framework-guru/sfg-blog-posts/master/pom.xml`
5. Click on the Wordpress Editor where you want to insert the Code Listing.
6. Click the **Crayon** button.
7. Copy the updated URL in the **URL** text field.
8. Ensure **Default** is selected in the **Language** drop-down list, accept the other default settings, and click **Add**.
9. Click the **Preview** button to ensure that the code snippet is being displayed as expected.
#### How to add an Output Snippet to a blog post?
To add an Output Snippet to a blog post:
1. Click on the Wordpress Editor where you want to insert the Output Snippet.
2. Click the **Crayon** button.
3. Paste the output snippet in the** Code** text box.
4. Click the **Don’t Highlight** checkbox at the top right of the Crayon Editor.
5. Click the **Preview** button to ensure that the output snippet is being displayed as expected _without syntax highlighting_.
#### How to resize the code editor to control the amount of code to display?
At times you might need to add code having a large number of lines. In such scenarios, you can specify the height of the code display box so that the code is not displayed in entirety on the Web page. Instead, users can scroll to view the code.
The standard maximum height of the code display box is 500 pixels.

To resize the code display box:
1. After adding your code in the Crayon Editor, scroll down to the **Settings** section.
2. In the **Metrics** field, select the **Height** checkbox and accept the other default settings.
3. Click **Add**.
4. Click the **Preview** button to ensure that the code is being displayed as expected.

#### How to add an image to a blog post?
To add an image to a blog post:
1. Click on the Wordpress Editor window where you want to insert the image.
2. Click the **Add Media** button.
3. Click the **Upload Files** tab.
4. Drag and drop the image file to add or click the **Select Files** button to select the file from your computer.
5. Once the upload completes, add an alternate text for the image in the **Alt Text** text field. 
6. Add a description of the image in the **Description** text field. 
7. Click the **Insert into post** button.
8. Click the **Preview button** to ensure that the image is being displayed as expected.

#### How to add links to external resources?
To add a link to an external resource:
1. In the WordPress Editor, select the text that you want to convert to a hyperlink.
2. Click the **link** button.
3. Add the URL of the link resource in the **URL** text field.
4. Select the **Open link in a new tab** checkbox.
5. Click the **Add Link** button.
6. Click the **Preview** button.
7. On the page preview, click the hyperlink to ensure that the resource opens in a new tab on the browser.

#### How to select categories for a blog post?
In SFG WordPress, each post is associated with one or more categories. Categories are displayed below the post title when the post is published.
There are predefined categories that you can find in the WordPress Editor. 
To select a category:
1. Locate the **Categories** pane on the right side of the WordPress Editor. 
2. Select the categories you want to associate the post with.
3. Click the **Preview** button.
4. On the page preview, ensure that the selected category(s) are displayed below the post title.

#### I could not find relevant categories for my blog post.
If you do not find a relevant category for your post, you can add your category.
To add a category:
1. Locate the **Categories** pane on the right side of the WordPress Editor. 
2. Click the **Add New Category** link.
3. Type the category name in the text field.
4. Select the parent category from the **Parent Category** drop-down list.
5. Click the **Add New Category** button.
6. Select the category you added.
7. Click the **Preview** button.
8. On the page preview, ensure that the selected category(s) are displayed below the post title.

#### How to highlight inline code in a blog post?

In a blog post, Inline code, class names, method names, keywords, and so on should be highlighted using this <span> tag. 

`<span class="theme:classic lang:default decode:true crayon-inline">LinkedList</span>`
#### How to add tables to a blog post?
You can use the `[table]`, `[table_tr]`, `[table_td]` constructs to add a table to a blog post.
Example:
`[table width="30%" column_widths="40%|30%|30%" border="1"]`
`[table_tr]`
 `[table_td]Operation[/table_td][table_td]ArrayList[/table_td][table_td]LinkedList[/table_td][/table_tr]`
`[table_tr][table_td]<span class="theme:classic lang:default decode:true crayon-inline">get(int index)</span>[/table_td][table_td]Runs in constant time i.e <span class="theme:classic lang:default decode:true crayon-inline">O(1)</span>[/table_td][table_td]Runs proportionately to the amount of data because it has to traverse the list from the beginning or end (whichever is closer) to get to the n-th element. A time complexity of <span class="theme:classic lang:default decode:true crayon-inline">O(n)</span>, on average. However, for <span class="theme:classic lang:default decode:true crayon-inline">index =0</span>, it is <span class="theme:classic lang:default decode:true crayon-inline">O(1)</span>[/table_td]`
`[/table_tr]`
`[/table]`
