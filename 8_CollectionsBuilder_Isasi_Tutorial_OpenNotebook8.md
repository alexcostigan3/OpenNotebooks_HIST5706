1. Project Overview
	- Tutorial purpose (for me): learning to create an accessible way of presenting historical materials to a public audience (stemming from my current Public History focus/MRE)
	- CollectionBuilder seemed accessible not only to new audiences but also to me as I could pull objects already hosted online. This was great as a first-year Master's student, because I don't have the breadth of sources for my MRE yet.
	- First Steps:
		- Learn how CollectionBuilder works.
		- Become more familiar with metadata and CSV files.
		- Understand how GitHub repositories can be used to create and publish websites.
			- Thankfully, I'm already familiar with this because of the structure of HIST 5706.
		- Experiment with presenting historical objects in an online exhibition.
		- Learn how to customize a digital exhibition without needing extensive programming experience.
		- Identify the difficulties involved in moving from an existing digital collection to a functioning public-facing website.

2. Understanding the Tutorial
	- What is CollectionBuilder? CollectionBuilder is an open-source tool for creating digital collection and exhibition websites. It uses metadata to organize and display digital objects.
		- The version used in the tutorial was CollectionBuilder-GH (CB-GH), which works with GitHub Pages.
		- An important feature of this approach is that the digital objects remain hosted by their original repositories. CollectionBuilder uses links to those objects rather than requiring me to upload duplicate copies. This is useful because it allows the exhibition to focus on curatorial interpretation, organization, and accessibility rather than the technical work of hosting and maintaining the original objects.
	- I chose to follow the same collection that the tutorial did (Bruce Peel Special Collections) as I did not have a story/project online, and I wanted to be able to compare my results directly with the tutorial.
		- Collection identifier: "bpsc_playbills," the corresponding search query is: "collection:(bpsc_playbills)"
	- The tutorial explains that an additional search term could be used to narrow the collection (I did not do this, for simplicity reasons). For example: "title:(hamlet) AND collection:(bpsc_playbills)"`
	- I wanted to work with a smaller sample rather than the entire collection of more than 800 objects. I therefore selected 50 results for the exercise.
		- I wanted to learn the CollectionBuilder process without having to manage and clean metadata for the entire collection.

3. Prep
	- There are three main prerequisites: 
		- Knowledge of Markdown
			- I explored the suggested tutorial on using StackEdit to learn this process, but skipped around initially so I could get into the depths of the tutorial.
		- Experience managing GitHub
		- Experience managing metadata in CSV format
			- Definitely worth reviewing the CollectionBuilder metadata help link embedded in the tutorial later on.
	
	- Markdown:
		- Markdown is a way of formatting text files using a relatively simple syntax. It allows text to remain readable in plain text while also being rendered into a formatted webpage.
			- For example, Markdown uses symbols to create headings, lists, links, and other formatting elements.
				- I did not realize until completing my tutorial that Obsidian (what I use to write my notes) uses Markdown and I was probably more familiar with it than I once thought.
		- I initially assumed that I could figure this out as I went along. This was sufficient for the earlier steps, but the About page and other interpretive pages require a better understanding of Markdown.

4. Gathering Metadata from Internet Archive
	- The tutorial instructs users to:
		- Open the Internet Archive Advanced Search form.
		- Enter a query to isolate the desired collection.
		- Select the metadata fields to export.
		- Choose the number of results.
		- Select CSV as the output format.
		- Download the resulting metadata file.
	- I used the term bpsc_playbills to locate the playbills.
	- The metadata exported from the Internet Archive is not automatically ready for CollectionBuilder. The Internet Archive provides its own metadata fields, but CollectionBuilder has particular requirements for the information it uses to identify, display, and link objects. This meant that downloading the metadata was only the beginning of the process.
		- However, I did not discover this until later through trial and error in GitHub.
	- Initially, I also selected the wrong fields of information (I thought what I selected was correct), so it's important to note to definitely collect these fields: date, description, identifier, publisher.

5.  Cleaning/Prepping the Metadata
	- Next, the tutorial calls for you to clean the metadata by reviewing the CollectionBuilder requirements (again, I had not realized yet that the CSV file would differ from the specific CollectionBuilder requirements), so I checked for glaring issues such as spaces between words (there were none) and continued. This was incorrect and resulted in issues later.
	- Important field: objectid
		- The tutorial explains that objectid should:
			- Preferably be lowercase.
				- Mine were all in uppercase, and I did not change them; this caused no issues.
			- Contain no spaces or special characters, apart from permitted hyphens and underscores.
			- Be unique for each object.
		- However, I later discovered that the more immediate problem was that my identifier column was still named identifier, rather than objectid. I eventually changed the column name to objectid while retaining the existing identifiers.
			- This is important because the name of the metadata column tells CollectionBuilder which information to use, while the values inside that column identify the individual objects.
			
	- I would do this entire process differently, as my laziness set me up with the most issues.
		- If I repeated this process, I would:
			- Check the column headings against CollectionBuilder's required metadata fields first and foremost.
			- Confirm that every object has a unique identifier.
			- Check for blank or inconsistent values.
				- (I had some blank values that I skipped over; I'm not sure what that did to my website/final product, but it seems to be okay.)
			- Verify that the metadata contains the information needed to locate the original digital objects.
			- Confirm the file format before uploading anything to GitHub.
		
	- I later discovered (through asking GitHub Copilot) what was missing from my CSV file and figured out that I needed to add more sections I did not have. This will come in later.
		- Including: filename (link) and format (pdf).

6. Setting up CollectionBuilder on GitHub
	- The next stage involved creating a GitHub repository using the CollectionBuilder-GH template. Here, I could simply replicate the existing repository to be able to edit it on my account.
	- The tutorial explains three major areas of the repository:
		- *Data:*  contains the metadata files and configuration CSV files used by CollectionBuilder. This is where I would eventually upload my own metadata file. The files embedded determine how metadata is displayed, searched, browsed, and organized. This is where I would eventually upload my own metadata file. 
		- *Includes and Layouts:* These folders contain the HTML and Liquid files that determine how different sections of the website are constructed. The tutorial does not require extensive editing of these files, although certain customization steps involve modifying them.
		- *SASS and Assets:* These folders contain files associated with the website's visual presentation and supporting assets. The assets folder is particularly important because it can contain images used in the website, such as a homepage banner.
		- It does not specifically go over the config.yml file, but it is important to state here as this is where a majority of the editing in the early stages is done.

7. Uploading the Metadata to GitHub
	- Once the repository was created, I navigated to the data folder.
	- The tutorial instructs users to:
		- Open the repository.
		- Select the data folder.
		- Click Add File.
		- Upload the prepared metadata CSV.
		- Commit the changes.
	- At this stage, the metadata file was available in the repository, but the website still needed to be configured to use it.
	- Important to note: Uploading the CSV file does not automatically tell CollectionBuilder to use that file. The configuration file must also be updated to match the filename that was just uploaded.

8. Configuring CollectionBuilder
	- The next step was editing config.yml 
		- Under the # COLLECTION SETTINGS heading, the tutorial instructs users to change "metadata: demo-metadata"; I copied the exact name of the tutorial, which was "ph-demo-playbills"
				- Note: "ph-demo-playbills" has to be the exact name of the CSV file you uploaded in the data folder for this to work.
	- You need to remove the ".csv" in this case. (Ex. a saved CSV file would be "ph-demo-playbills.csv" so all they are asking u to do is remove the .csv as a filename)
		- This became important during my later troubleshooting because I initially misunderstood the difference between a file's name and its actual format.

9. Publishing the Website and Troubleshooting
	- To publish:
		- Navigate to: Settings -> Pages
		- Then:
			- Select the deployment source.
			- Select the appropriate branch (main).
			- Leaving the folder as /root.
			- Saving the configuration.
	- GitHub then builds and deploys the website; my first attempts did not produce the expected result. I encountered problems related to both the format of my metadata file and the information contained within it.

	- **Issue 1: the file was not actually saved as a CSV 
		- What I observed:
			- GitHub Pages was not successfully building the website.
			- The error information indicated a problem with the metadata file's format.
			- Initially, I did not understand what was wrong because I thought I had already exported my spreadsheet as a CSV.
			- I had been opening and working with the spreadsheet in Apple Numbers.
			- The problem was that the document was still being saved as a Numbers document, rather than as a genuine CSV file.
				- I thought because I was exporting my data from Internet Archive as a CSV file, it was just opening in Numbers and saving as CSV, but that would require an extra step (simply just export to CSV).
			- My file also had a .numbers extension, which I figured I could delete similar to the .csv extension.
		- What I tried:
			- I followed the tutorial's instructions about removing the .csv extension from the metadata filename when referencing it in config.yml. However, my file also had the .numbers extension.
				- I thought I could keep the .numbers extension and remove the .csv extension as that is what the tutorial called for, but this was incorrect and pointed to a deeper issue.
		- How I investigated the problem:
			- I went back to the tutorial and reread the section explaining how to prepare and export the metadata file, and compared the instructions with what I had actually saved on my computer.
			- This helped me recognize that I had not properly exported the document as a CSV file in the first place.
		- How I fixed it:
			- From Numbers, I furthered and chose export to CSV, as opposed to saving the Numbers file to my computer.
	
	- **Issue 2: The metadata fields did not meet CollectionBuilder's requirements** 
		- What I observed: 
			- Even after successfully exporting the metadata as a CSV, my website still did not display the playbill collection correctly.
			- The file was now in the correct format, but CollectionBuilder was still unable to interpret all the information in it as expected.
		- How I investigated the problem:
			- I slowed down and returned to the tutorial, rereading the sections explaining CollectionBuilder's metadata requirements, particularly the instructions about the fields needed to identify and display each object.
			- I realized that I had not properly adapted the Internet Archive metadata to CollectionBuilder's required structure.
			- The most important changes were:
				- Renaming identifier to objectid
				- Adding a filename field
				- Adding a title field
				- Adding a format field
		- How I fixed it:
			- I revised the metadata spreadsheet and added the missing information.
			- The identifier column was renamed objectid
			- I added the filename column, which needed to contain the Internet Archive viewer URL for each playbill.
			- I also added the title and format information.
			- Because the playbills were PDF objects, the format value needed to identify them as PDFs.
			- The Internet Archive viewer URL was particularly important because it connected the metadata record to the actual digital object.
			- I then exported the corrected metadata as a CSV again.
		- What I learned: 
			- The metadata file has to be understood as a structured set of instructions and descriptions, rather than simply a spreadsheet containing information about historical objects.
			- I also learned that the Internet Archive identifier and the CollectionBuilder object ID are related but not interchangeable as column headings. The existing identifiers could be retained as values while the column itself was renamed to meet CollectionBuilder's requirements.
			- A successful upload does not establish that the metadata is valid.
			
		- Re-uploading the correct metadata:
			- After fixing the metadata fields, I needed to upload the revised CSV to GitHub.
			- I returned to the data folder and uploaded the corrected file.
			- I removed the older versions that were no longer needed so that I would not accidentally continue using the wrong metadata file.
				- I was doing this with each new file imported. 
			- I then returned to config.yml and updated the metadata reference to match the new filename.
			- My presentation identifies the updated file as the third version of the metadata file (referred to as ph-demo-playbills3)
			
		- Finally, successful publication!

10. Customization
	- Once the website was successfully published, I moved on to the customization stage. This section of the tutorial involved making the exhibition more appropriate for its particular collection and audience.
	- The tutorial provides several different customization opportunities. However, I did not complete every possible customization. I felt as though my knowledge of the collection was not enough to justify editing the information provided and bringing in random new details. 
	
	- Homepage:
		- The homepage can be customized by changing:
			- The site title.
			- The tagline.
			- The description.
			- The logo.
			- The banner or featured image.
		- These settings are primarily managed through config.yml and the theme configuration.
		- I followed the instructions to examine the homepage settings:
			- Under **#SITE SETTINGS**, update your site’s title, tagline, and description.
		- The purpose of this step was to make the site identifiable as an exhibition about the Bruce Peel Special Collections playbills rather than leaving it as an unmodified demonstration template.
		- Here I included a description stating: "This is an example of how to use CollectionBuilder by importing digitized collections from Internet Archive. Completed for HIST5706."
			- And the title is changed to: "Dig5706 CollectionBuilder Tutorial English Playbills Collection"
		
	- Banner Image:
		- The banner image can be added by editing theme.yml in the data folder.
			- It provides two possible approaches:
				- Use an object already included in the collection.
				- Upload a separate image to the /assets/img folder and reference that image in theme.yml.
		- Because my collection consisted of PDF objects, I could not simply use one of the collection's images as the featured image. (The tutorial's example used a collage of playbill covers.)
		- The tutorial said they had a file to use in this section, but I decided to source my own. So I found an image associated with Bruce Peel Special Collections and uploaded it to the repository.
			- To do this: edit the theme.yml in the data folder. Upload your image to the /assets/img folder and then add that path to the theme.yml file in the data folder.
	
		- **Issue 3: the banner image was not displaying on the website:
			- What I initially did:
				-  I edited the featured-image setting in theme.yml
				- I changed the tutorial's example image filename to the filename of my uploaded image: Image_of_Bruce_Peel_Special_Collections.png`
				- I then ran the website build.
				- GitHub indicated that the checks had passed, but the image still did not appear on the homepage. This was confusing because I assumed that a successful build meant the image path was correct.
			- How I investigated the problem:
				- I checked the tutorial again and compared the example path with the way I had referenced my own image.
				-  I realized that I had entered the image filename but had not included the full path to the folder where the image was stored.
				- The image was located in the repository's assets/img folder, so I had to rename the path "assets/img/mage_of_Bruce_Peel_Special_Collections.png" and it worked!
				
	- Front-page content boxes:
		- The homepage contains several content boxes that help visitors browse the collection. These can be modified by editing layouts/home-infographic.html 
		- The tutorial demonstrates how to:
			- Remove content boxes that are not useful.
			- Change the order of the boxes.
			- Change the labels used for particular categories.
			- Remove the location box if the location metadata is not useful to visitors.
			- Remove the objects box if it does not provide meaningful browsing information.
		- I followed the tutorial's instructions to remove the sections that were not relevant to my collection (as it uses just PDFs, not a mix of multiple formats):
			- Edit the home-infographic.html file in the layouts folder.
			- Locate the line of code that includes field="location", then delete the entire line.
			- The tutorial suggests removing the objects box line of code "({% include index/objects.html %})," since everything in our example exhibition is a PDF and it did not provide the viewer with any useful information to browse. 
						
	- Item Page:
		- The item page is the page that displays an individual digital object alongside its associated metadata.
		- The item page can be customized through: data/config-metadata.csv
		- This file controls which metadata fields appear on the item page and how they are presented.
		- The tutorial demonstrates how to:
			- Add new metadata fields.
			- Change the display labels.
			- Change the order of fields.
			- Make particular fields browsable.
			- Add external links.
			- Separate multiple values using semicolons.
		- The browse_link setting can be changed to true to allow visitors to click on a metadata value and find other objects associated with that value.
						
	- Navigation and Browsing:
		- The search and browsing functions are controlled by configuration files in the data folder.
		- Two particularly important files are:
			- config-search.csv`
			- config-browse.csv`
		- If I add a new metadata field to the item page, I also need to add it to the search configuration if I want visitors to be able to search for that information. Similarly, if I want a metadata field to function as a browsing category, I need to add it to the browse configuration. 
		- I did not have enough additional metadata to justify retaining all of the default browsing and search sections. I therefore removed several sections that were not leading to useful information (location, map, and subjects). I wanted to avoid presenting visitors with browsing options that did not really lead anywhere. 
							
	- About Page:
		- The about page is an opportunity to provide additional interpretive information about the exhibition.
		- It is located in the page folder as: about.md`
			- This section is where Markdown becomes particularly important.
		- Here, informational pages use Markdown and a YAML block to configure their display.
		-  The YAML block contains three important elements:
			- Title`
			- Layout
			- Permalink`
		- These are placed between three dashes at the beginning and end of the block.
		- The tutorial suggests using the About page to explain:
			-  Why the exhibition exists.
			- Who curated the collection.
			- Who contributed to the exhibition.
			- Who created and maintains the website.
			- Whether the project received funding.
		- I did not substantially edit the About page because I did not yet have enough interpretive information prepared for the collection. I did, however, remove the section that the tutorial instructed me to remove.
		- I did not notice a significant visual difference on the website afterward, and I unfortunately did not take screenshots of the page before and after the change.

11. What Would I Do Differently?
	- Before starting
		- Read the metadata formatting instructions carefully.
		- Review the UTF-8 encoding guidance.
		- Make sure I understand the distinction between CSV and Numbers files.
		- Decide which objects I want to include.
		- Identify the metadata fields that CollectionBuilder requires.
		- Keep a copy of the original Internet Archive metadata export.
    - While preparing the metadata
	    - Check the column headings before uploading.
	    - Rename and create the necessary fields before proceeding.
	    - Verify that every object has a unique ID.
	    - Check the Internet Archive URLs.
	    - Check that the format values are correct.
	    - Export an actual CSV file and verify it before uploading.
    - While building the website
	    - Keep track of which metadata version is being used.
	    - Record changes made to config.yml.
	    - Avoid deleting example files unless necessary.
	    - Check GitHub Actions after each major change.
	    - Test the published website rather than relying exclusively on the build status.
    - While customizing
	    - Decide what information would actually be useful to visitors.
	    - Customize the browsing categories based on the available metadata.
	    - Add descriptive information where it contributes to the exhibition.
	    - Keep track of image paths and file locations.
	    - Use the About page to explain the purpose and historical significance of the collection.

12. What I Learned If I Return to the Project
	- Overall, I found  Isasi's CollectionBuilder tutorial to be accessible, well-organized, and relatively easy to follow once I understood the relationship between the different files.
	- The most significant challenge was not actually creating the website. It was preparing the information so that the website could interpret it correctly. 
	- The most useful experience was learning how to troubleshoot.
		- My first instinct was to assume that the website was not working because I had done something wrong in one general sense. However, slowing down and returning to the tutorial helped me identify separate problems with separate solutions.
	- I also know that a successful build is not necessarily the same as a fully functioning exhibition. It is important to examine the actual website and determine whether the objects, links, images, and browsing features are working as intended.
		- My final website is pretty lacklustre, but if I were to return with my own collection in mind, this would be more extensive.
