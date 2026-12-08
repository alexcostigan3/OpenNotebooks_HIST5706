
- What we have done:
	- Used Instagram Research Helper to pull the first 100 from both Colonial Williamsburg and Upper Canada Village's social media pages. 
	- These 100 photos will serve as a random sample of their social media presentation.
	- After doing this, we have folders of images and two sets of JSON metadata

- Now we must:
	- Convert (unwind/flatten/reshape) the nested JSON into CSV
		- This makes it so you can read and analyze the metadata (aka plug it into a text analysis)
	- Tag the images, then compare and contrast the tags from our personal assumptions with the tags on their public social media.
	- From that, we can begin an image analysis.
	- Gwen reshaped the JSON to CSV and got this:
		- (Identical format for both living history villages)
	![[Screenshot 2026-11-29 at 3.12.16 PM.png]]

- Ideas to Analyze:
	- Visual similarity
	- Image classification
	- Object detection
	- Visual tropes
		- gender, skin colour, crafting, advertisement, engagement, skill, hands-on, war imagery, etc. 
	- Representation vs. Tags
	- Sound (audio files that were pulled)--> what does tying the sound to the image mean for our data; to the atmosphere of each village?
	- Image segmentation
		- Composition, saturation, colour schemes, brightness, depth, etc.

- So...
	- Look at: distantviewing.org/dvexplorer 
		- Load images into the model, and it will output (itself) conclusions about the images
	- What we can do to put more human effort in:
		- Follow the notebooks in their suggested repositories
		- Use Google Colab features to explain the steps (rather than having Colab do the function)
	- Then, give tags for all the different tropes represented. From here, we can do a network analysis
		- Node: trope; Edges: images
			- This will showcase similarities and differences between the two institutions

- Other options: image similarity through PixPlot (try after attempting Distant Viewing Explorer)
	- Keep in mind that PixPlot was running on Python 3.8 and may be outdated (though as of 2021 it seems to be running); still, let's be cautious
	- What should happen:
		- Bundle together different algorithms
		- Use the command in the terminal: PixPlot
		- Hold a folder with all images and a CSV with metadata
		- Downloads a generic image model 
		- Drops images through the model/network
		- Turns an image into numbers that describe the image (vectors)
		- Measures the angle of difference between them (the smaller the angle, the more similar)
		- Makes a website and compresses 4d data into 2d data to have similar images overlap
			- This website has multiple functions to display the overlap of data

So, next steps:
1. Unwind the JSON data
2. Shuffle images and split between Gwen and me
3. Assign our own tags 
4. Repeat until we agree on the same tags (and condense similarly worded tags into one umbrella category)
5. Final assignment of tags; analyze and quantify that
6. Create a network visualization of the tagging practice as OUR reaction
7. Then, compare our tags to the tags on the public account 
8. Drop to visual toolkit: how colour, saturation, object, background, etc. relate (adding metadata to images by using image model)

- What's inspiring this research
	- How these models underpin Google search engines, advertising, etc
		- How is the computer "version" of living history at odds with how we (the public!) see both institutions
	- Can we trust what a living history museum is showing us?

Distant Viewer:
- I am using Distant Viewer to try to analyze brightness + hue, image classification, and object detection.
	- Note: the more layered the analysis, the longer it takes (object detection took approx. 20 mins for each set)

- Brightness + hue did not tell us much, as it rated the images by colour on a number scale; we decided we could not make in-depth analyses based on this criterion:
	- ![[Screenshot 2026-11-29 at 3.21.53 PM.png|390]]
	- The output looked like this:
		- ![[Screenshot 2026-11-29 at 3.28.10 PM.png]]

- Image classification was interesting in terms of commentary on how these artificial intelligence systems do not understand/are not trained on historical objects. For example, imagery of two people working by a fire with tools was analyzed as a shoe shop, meat market, a butcher, and groom/bridge groom.
	- ![[Screenshot 2026-11-29 at 3.23.13 PM.png|477]]
	- The output then looked like this:![[Screenshot 2026-11-29 at 3.31.27 PM.png|463]]
	- Again, while interesting, it is not correct and therefore does not help push our comparison further.

- Object detection was clearly trained on a small number of results, as the objects that were being picked up were repetitive or consistently incorrect/misguided.
	- ![[Screenshot 2026-11-29 at 3.25.26 PM.png|476]]
	- There is one chair in the image, but the detection picked up 3 somehow.
	- The output looked like this: ![[Screenshot 2026-11-29 at 3.33.44 PM.png|486]]
	- This is interesting in the same way that the image classification was. If successful, we would have a great frequency list of objects, but it is still rather unspecific and does not provide further analysis that we could have made on our own by scrolling through their page(s).

- Therefore, using Distant Viewer was a good practice in learning how artificial intelligence understands these sites and objects, but it does not further our interpretation of these social media pages as Master's students. 
- Next, we will have to try PixPlot or change direction to a textual analysis of the original metadata (or both).

- * I realized after that because I am not downloading my Obsidian file as a pdf but uploading it as a markdown file the images cannot be seen, but they will be in Gwen and I's presentation!
