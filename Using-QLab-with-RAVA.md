# Preparing for QLab

Before activating the QLab license, there are several things you can do ahead of time. It's a good idea to start with this *before* QLab is activated, because this will make the transition to QLab much easier for you if you haven't used QLab before.

## Checking Folder Structure

After following the guide in the [README](https://github.com/vstenby/RevueAVAssistant/blob/main/README.md) file, you should have a repository that looks something like this. As you can see below, I have created a "Revue2020" project. 

<p align="center">
<img src="https://user-images.githubusercontent.com/35364024/154841739-cacd7d8f-304d-4d3b-9b43-3879f5fced57.png">
</p>

If you populated the `tex`-folder with the Overleaf link, your `pptx` folder and the corresponding folders in `lyrics` should be populated. If not, you should populate the `tex` folder yourself by downloading your revue songs and rerun RAVA. Once your `lyrics` folder is full of folders with png files, you're ready to move on to the next step!

## Reading Through the Lyrics

Ahead of activating the QLab license, you can also start looking through the lyrics and asking the singers to do the same. From experience, I have here listed the most common things you'll need to fix and how to fix it. 

### Wrong Lyrics

Sometimes, the lyrics are just plain wrong. Ask the singers to change the tex files to what they're actually singing.

### Line Splits

If a line becomes too long, `python-pptx` will split it across multiple lines. Of course, it does not account for context so you will have to do some line correction yourself. Making use of line splits make it easier for the audience to read, so make sure to go through the lyrics and set some `\n` to force new lines. 

New line doesn't match up with song           |  New line matches up with song
:-------------------------:|:-------------------------:
`Noget at drikke det ku' du godt bruge`| `Noget at drikke \n det ku' du godt bruge`
![Acapella03](https://user-images.githubusercontent.com/35364024/154842713-1ec6f3c6-c51f-4b7e-860d-256b04172331.png) |  ![Acapella03](https://user-images.githubusercontent.com/35364024/154844684-cf1324df-12d1-42db-805c-82541bd4f9b0.png)

### Fixing Spelling Errors
Yeah, basically fix spelling errors in your tex files. And check line changes as well. 

With spelling error             |  Without spelling error
:-------------------------:|:-------------------------:
`Når Karl endelig kommer frem, er proffesorren begyndt`| `Når Karl endelig kommer frem,\n er professoren begyndt`
![Karls_sang16](https://user-images.githubusercontent.com/35364024/154845464-3a0ac1f3-ff6d-47b0-9957-5822d132f057.png)|![Karls_sang16](https://user-images.githubusercontent.com/35364024/154845969-53669c1f-e34d-4553-88e6-d6fdcb44ff27.png)

### Splitting Text Across Slides
Sometimes there's too much text on a single slide. This can give away funny lines since the audience can read them ahead of them being sung. Break it up over several lines in the tex file. By changing:
```
Så han spiser en frysepizza, og er en ensom dreng
```
to
```
Så han spiser en frysepizza, 
og er en ensom dreng
```
the two lines are split across two slides. 


### Inserting Blank Slides

Instead of inserting the blank slides yourself, you can also ask RAVA to make one. This can be used after e.g. a chorus to prepare the audience for the next verse. This can be done as follows:

```
Noget at drikke \n det ku' du godt bruge
<blank>
```

gives the following output:

Slide with text           |  Blank slide 
:-------------------------:|:-------------------------:
![Acapella03](https://user-images.githubusercontent.com/35364024/154844684-cf1324df-12d1-42db-805c-82541bd4f9b0.png) |  ![Acapella04](https://user-images.githubusercontent.com/35364024/154845215-66325796-80ac-4853-ac31-a4bd484ab447.png)


### Keep dialogue outside of the obeylines-environment

RAVA basically works by taking anything from `\begin{obeylines}` to `\end{obeylines}` and ignoring lines starting with `\`. Therefore, remove dialogue from the song as seen below. Therefore comments inside the obeylines become slides. 

```
\textbf{Sanger 2} \vspace{2pt}
Laura, din fysikkarakter, den er kommet op på Inside. \vspace{10pt}

\textbf{Sanger 1} \vspace{2pt}
Åh, jeg ved ikke. Hvad hvis jeg er dumpet igen? \vspace{10pt}
```

becomes:

A comment inside a song           |  ... yeah, doesn't look great does it?
:-------------------------:|:-------------------------:
![Dumpede_igen25](https://user-images.githubusercontent.com/35364024/154847189-15afa84b-4f57-4283-beb8-e33185ee1329.png)|![Dumpede_igen26](https://user-images.githubusercontent.com/35364024/154847198-0b63171e-61d8-4583-82d7-6a78669b514f.png)

A quick fix could be disabling the environment temporarily for the comments. 
```
\end{obeylines}
\textbf{Sanger 2} \vspace{2pt}
Laura, din fysikkarakter, den er kommet op på Inside. \vspace{10pt}

\textbf{Sanger 1} \vspace{2pt}
Åh, jeg ved ikke. Hvad hvis jeg er dumpet igen? \vspace{10pt}
\begin{obeylines}
```

### Unsupported LaTeX commands

While it would be cool for future use, commands such as `\textit{}` or `\textbf{}` doesn't work yet. Just keep it out of the tex. 

# Getting Started with QLab

Once the QLab license is activated, you have a lot to do. I'll help you here with the basics, but odds are you probably need to play around with it yourself if you want to do something more complicated. Otherwise you can check out the QLab file for previous projects. 

## Before opening QLab
* **Change the projector backgrounds to black!**. Alternatively insert a black page in QLab, but changing the projector backgrounds to black is easier on the computer!

## Creating a Project and Video Surfaces

First thing you want to do is to create a new project, put it in the `qlab` folder of your project and set up your video surfaces. In the video below, you can see how to do it. If you have two projectors running, make sure to make three video surfaces. One surface for each projector and one surface, where you have both projectors.

1 | 2 | 3 | 4 | 5 
:-:|:-:|:-:|:-:|:-:|
![Image 1](https://user-images.githubusercontent.com/35364024/154849236-350a2a7c-a7de-4fcf-adeb-4f7ac263af71.png)|![Image 2](https://user-images.githubusercontent.com/35364024/154849244-174733a5-299f-4631-875d-508408a1c542.png)|![Image 3](https://user-images.githubusercontent.com/35364024/154849259-ba56c1a4-b7bc-420d-8ce0-7a5dffaa8cd0.png)|![Image 4](https://user-images.githubusercontent.com/35364024/154849279-bdf05cda-d777-4bb8-bce5-f55b373143e6.png)|![Image 5](https://user-images.githubusercontent.com/35364024/154849293-c89a4935-1f22-4a46-bdd6-9bc9c01e410d.png)



## Adding lyrics

## Adding video

## Adding music and sound effects

## Important Stuff to Write About:

* Make sure that your images aren't the one in trash. 

