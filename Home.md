Fow is a command line tool for an image file processing workflow. It gives support for camera export, renaming, organizing in projects up to export the final images to defined destinations. Fow offers single commands to replace stupid drag'n drop steps, but fow doesn't offer commands for workflow steps you can do better with existing tools (for instance developing images with darktable).

## Requirements

Fow is written in Python 3.5 on Ubuntu, so it can be executed on any platform. But multiple linux bases system commands are used, so it should run on any linux system. There is a deb file you can direct install on your Ubuntu bases system. Fow mandatory needs following installed components on your computer:
* Python
* exiv2
* exiftool

## What fow is - and what it's not 
Fow is structured in a single folder system, placed every where you want. There can be multiple fows on your system. Fow supports a workflow based processing by having a command for those workflow steps, no better tools exists. Fow is stateless, and doesn't store any step status. There is no undo mechanism, but every modifying command has a 'test' option.
A fow directory structure will look like this:
* myFowDir
    * 00_Inbox
    * 01_Import
    * 02_Progress

## Workflow
A good way to understand fow is to understand the workflow process. The fow workflow consist of the following steps.
1. Import datai
