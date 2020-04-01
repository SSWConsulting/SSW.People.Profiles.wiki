## Profile Data
1. Click the Edit icon to start:
![Click on the pencil icon to start editing](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Profile-01.png?raw=true)
**Figure: You can make all the necessary changes on your internet browser.**

2. Your .md file looks something like this:
![You'll see a table and a lot of text](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Profile-02.png?raw=true)
**Figure: This is your profile in Markdown.**

This is a breakdown of the default profile. The **bolded** segment is your profile data and will need to remain in your file, but anything after that is example markdown and can be safely replaced. 
* Your **name** needs to match your name in CRM.
* You can edit anything in _italics_
* Underlined entries cannot be left blank.

```
---
currentEmployee: true
id: "bobnorthwind"
name: "Bob Northwind"
nickname: "Bobby"

category: "Developers"
role: "Sample Profile"
qualifications: "Sample"
location: "Sydney"

blog: "https://www.ssw.com.au"
website: "https://www.ssw.com.au"
facebook: "bobnorthwind"
skype: "bobnorthwind"
linkedin: "bobnorthwind"
twitter: "bobnorthwind"
github: "bobnorthwind"

quote: "Working together to provide solutions to problems every day"
quoteAuthor: "Anonymous"
---

A lot of text!
```
***

## Using Markdown
> Hint: you can use [https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a complete guide to Markdown

Once you've edited your profile data, write a few paragraphs about yourself. You can add images, tables, and video, according to markdown formatting. Below are some of the basics to give you a head start.

### Headings:
```
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

### Links:
```
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")`
```
### Tables:
```
Colons can be used to align columns.
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | 600 |
| col 2 is      | centered      |   2 |
| zebra stripes | are neat      |     |
```
### Video:
```
`youtube: 2G7z2mF7Onk`
```

### Quote:
```
> A quote looks like this
```

## Badges
Badges can be added via the following markdown:

```
[[imgBadge]] | ![Image Alt Text](../badges/Logo-Name.png)
```

### Available Badges
TODO: Add Badges

### Adding your own Badges
If you'd like to add your own badges, please make sure they are compliant:
* Square and 135px width and height
* Named correctly as either Developer, Designer, SysAdmin, or Certification – followed by the name of the badge
* Uploaded to the /badges folder
![The location of the badges folder](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Badges-01.png?raw=true)
**Figure: Badges can be found in the root of the People repository**

* Added as an available badge to this wiki entry

See Images for how to upload items to the repository

## Images
### Using Images:
Large image with no limit on width 
```
[[imgLg]] | ![Large image alt text](./Images/Bio/cat_computer.jpg)
```

Medium image will stretch to maximum 400px wide
```
[[imgMd]] | ![Medium image alt text](./Images/Bio/cat_computer.jpg)
```

Small image will stretch to maximum 200px wide
```
[[imgSm]] | ![Medium image alt text](./Images/Bio/cat_computer.jpg)
```

### Uploading Images:
1. All your images need to be kept in your Bio folder, located under Images:
![Keep your personal uploads together](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Images-01.png?raw=true)
**Figure: _Firstname-Lastname_ > Images > Bio**

2. Click on "Upload files":
![Click on upload](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Images-02.png?raw=true)
**Figure: Make sure you are in the correct folder**

3. You can upload as many images as you like:
![You can do bulk uploads](https://github.com/SSWConsulting/People/blob/master/_docs/images/Editing/Images-03.png?raw=true)
**Figure: Don't forget to add a check-in description before hitting "Commit changes"**

4. Reference your new images with the same syntax as above.

> Avoid spaces in filenames, use hyphens instead