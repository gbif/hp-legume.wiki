In order to add a news item in the Legume Data Portal, follow this instructions:  

1. Create a new file in the folder "\_posts" and name it using this protocol: yyyy-mm-dd-shorttitle.md
2. Add the following front matter:

\---  
title:  "Celebrating the work of Brazilian Leguminologists"  
date:   2023-09-25 09:00:00 +0100  
categories: ["conference"]  
lang-ref: 8ILC-celebration  
lang: en  
preTitle: 30 September 2023  
background: /assets/images/8ILC_celebration.jpg  
#background-size: cover  
ratio: 40  
thumbnail: /assets/images/8ILC_celebration.jpg  
\---  

Explanation for each parameters:  
 - **title**: title that will appear on the post, try to keep it short and informative
 - **date**: date and hour of publication
 - **categories**: it is used to group the same type of publication together, like a tag
 - **lang-ref**: has to be the same for english and french (or spanish if we add it). Allows to link the EN and FR page together, to switch from a language to another
 - **lang**: specify the language for the post (en, fr or other languages implemented)
 - **preTitle**: Specify the date. It will appear above the title and on the "card" on the home page
 - **background**: link to the image you want to use. Images have to be stored in /assets/images/
 - **background-size**: specify how the image appear (cover, contain). 'Cover' means that the image will cover entirely the space available, meaning that it will perhaps not be view entirely. 'Contain' means that the image will be fitted to appear entirely in the space available, which can result to space on the left, right, above or behind. Example [here](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size)
 - **ratio**: ratio of the image as it appears in the post. This ration depends on the image and the way you want it to be rendered. OPTIONAL - default is 40. Height in percentage relative to width
 - **thumbnail**: image for the "card" that will appear on the homepage. It is usually the same as the one in the post itself

Not all of the parameters are mandatory and you can remove them or comment them using the "#" sign. In this case, the parameter will not be taken into consideration when the site is builded.  
Some information is also available in the [GBIF-base-theme site](https://hp-theme.gbif-staging.org/layout/post) and in the [GitHub repo](https://github.com/gbif/jekyll-hp-base-theme/blob/master/pages/layout/post.md).  

 * Add the text, using markdown language and styling (*italic*, **bold**, ***both***, etc.)
 * If you want to add images, you need to add them in /assets/images/ and this in your text :  
 	\!\[](/assets/images/name-of-the-file.jpg)

3. Add content after the front matter. 
4. For the translation, create the exact same page in the respective language folder (fr or other).
5. Modify the 'lang' parameter to fit the language of the file, and translate the content
6. Save and do a commit. This will trigger the built of the staging portal
7. Once you have checked that the news item looks good on the staging portal, you can do a release of the production portal (or wait until you see fit)