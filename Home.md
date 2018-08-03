# Welcome to the EZ Imaris wiki!

Here I will try to document my Imaris related Python libraries, Imaris setup, as well as my Python XTensions.

In particular,
* [[BridgeLib|BridgeLib]] is a library I independently wrote to interface Python code with Imaris.
* [[TkDialog|TkDialog]] is the library I use to rapidly build simple Tk user interfaces for my XTensions.
* [[XTIPython|XTIPython]] is an XTension to use Imaris with Jupyter-notebook (IPython).
* [[XTInteractiveShell|XTInteractiveShell]] is the same idea but a much simpler Python REPL hook into Imaris.
* [[XTAtrous|XTAtrous]] is a GUI for my libatrous library (Ondelettes a trous).
* [[XTTrackPlot|XTTrackPlot]] is a GUI for generating (vector) flower plots suitable for publications.
* [[XTCalculator|XTCalculator]] is a channel calculator of simple channel operations.

# Howtos:
* [[RDP Multi-user Imaris|RDP_Imaris]]: Imaris on a Windows Server, accessed through RDP thinclients. Anyone else trying to do this? For example (as in our case), Imaris running on the Acquifer Hive? I will try to document as much as I can here. Also, I would love to hear how other people are trying to solve this.

# Tutorials:
* **Tutorial 0:** Here's a [Hello Imaris](https://github.com/zindy/Imaris/blob/master/tutorials/hello_imaris.ipynb) tutorial showing how to link Imaris and jupyter-notebook.

* **Tutorial 1:** [Number of cells vs time](https://github.com/zindy/Imaris/blob/master/tutorials/ncells_vs_time.ipynb) tutorial showing how to perform spot operations (counting unique spots / timepoints) using numpy and plotting the result using matplotlib.

All my code will be released under a permissive (Apache V2) license.