Fow is a command line tool for an image file processing workflow. It gives support for image loading from camera card, renaming image files, location tagging from track files, organizing images in projects up to export the final images to defined destinations. Fow offers single commands to replace stupid drag'n drop steps, but fow doesn't offer commands for workflow steps you can better do with existing tools (for instance developing images with darktable).

## Requirements

Fow is written in Python 3.5 for Linux based systems. There is a deb file you can direct install on your Ubuntu bases system or you can compile the source for any other Linux derivate. Fow mandatory needs following installed components on your computer:
* Python
* exiv2
* exiftool
* rsync

## What fow is - and what it's not 

Fow is structured in a single folder system, placed every where you want. There can be multiple fows on your system. Fow supports a workflow based processing by having a command for those workflow steps, no better tools exists ;-) 
Fow is stateless, and doesn't store any step status. There is no undo mechanism, but every modifying command has a 'test' option.
A blank new fow directory structure will look like this:
* myFowDir
    * .fow
    * 00_Inbox        
        * jpg
        * raw
        * video
    * 01_Import
        * jpg
        * raw
        * video
    * 02_Progress

The directory 02_Progress holds your projects, images will be sorted in. As an example, the directory could look like this:
* 02_Progress
    * family
        * summerHoliday2017
    * calendar
        * forGrandma
        * forMe
    * weekly
        * week01
        * week02

A project directory has a fixed structure and constists of five sub directories:
* week01
    * final
    * jpg
    * raw
    * video
    * work

## Workflow

A good way to understand fow is to understand the workflow process. Look at this overview:

![Fow Workklow](https://github.com/chs8691/fow/blob/master/docs/fow-workflowpng.png )

There is a deep dive into the workflow on [http://christian-schulzendorff.blogspot.de/2017/09/fow-foto-workflow-tool.html](Fow Blog) (German).