# Overview

This script includes the theming I used in my thesis "The use of Optimal Control in the Development of Motorsport Performance".
It features two palettes: [Okabe Ito](https://siegal.bio.nyu.edu/color-palette/) which is designed for color-blind friendliness, and the [Nord theme](https://www.nordtheme.com/docs/colors-and-palettes) which is an arctic bluish theme.

Finally, all the figure text is compiled in latex.

# How to use

Place the perfectFigs.m file in the active matlab path and run with:
```
run('perfectFigs.m');
```
This will apply all the appropriate settings. 
The next step is simply to apply the colors to your figures.
I use the Okabe Ito palette to separate categorical data and the Nord palette for everything else.

Sample color implementation:
```
plot(x,y,'Color',OI.blue); % Use Okabe Ito blue

plot(x,y,'Color',Nord.nord11); % Use Nord theme red
```

# How to export

To export the figures for publication it is recommended to export the figure from the matlab figure GUI. 
Go to Figure $\rightarrow$ Save as $\rightarrow$ Export to. 

From here adjust the figure to export as a .pdf and set content type to vector.
This will allow the figures to be zoomed in and out without distortion.

Finally, set the appropriate figure width for your publication.
A good strategy is to be equal to or 80% of the available text width.

# Examples

<p align="center">
  <img src="Examples/example1.svg" alt="example1 with Okabe Ito" width="90%">
  <br>
  <em>Example 1: Okabe Ito palette in dark mode</em>
</p>

<p align="center">
  <img src="Examples/example2.svg" alt="example2 with Nord" width="90%">
  <br>
  <em>Example 2: Nord palette in light mode</em>
</p>
