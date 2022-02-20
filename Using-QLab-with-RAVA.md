# Preparing for QLab

## Checking Folder Structure

Before activating the QLab license, there are several things you can do ahead of time. After following the guide in the [README](https://github.com/vstenby/RevueAVAssistant/blob/main/README.md) file, you should have a repository that looks something like this. As you can see below, I have created a "Revue2020" project. 

<p align="center">
<img src="https://user-images.githubusercontent.com/35364024/154841739-cacd7d8f-304d-4d3b-9b43-3879f5fced57.png">
</p>

If you populated the `tex`-folder with the Overleaf link, your `pptx` folder and the corresponding folders in `lyrics` should be populated. If not, you should populate the `tex` folder yourself by downloading your revue songs and rerun RAVA. Once your `lyrics` folder is full of folders with png files, you're ready to move on to the next step!

## Reading Through the Lyrics

Ahead of activating the QLab license, you can also start looking through the lyrics and asking the singers to do the same. From experience, I have here listed the most common things you'll need to fix and how to fix it. 

### Line Splits

If a line becomes too long, `python-pptx` will split it across multiple lines. Of course, it does not account for context so you will have to do some line correction yourself. Making use of line splits make it easier for the audience to read, so make sure to go through the lyrics and set some `\n` to force new lines. 

Bad             |  Good
:-------------------------:|:-------------------------:
`Noget at drikke det ku' du godt bruge`| `Noget at drikke det ku' du godt bruge`
![Acapella03](https://user-images.githubusercontent.com/35364024/154842713-1ec6f3c6-c51f-4b7e-860d-256b04172331.png) |  ![Acapella03](https://user-images.githubusercontent.com/35364024/154842713-1ec6f3c6-c51f-4b7e-860d-256b04172331.png)

