# Introduction and History
***
Palette 3 is a device made by Mosaic to handle as an external multimaterial unit (MMU). It is able to do so by fusing filament together through an automated process, allowing for multi-colored prints without the complications of swapping filament that current MMU systems face today.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/673a8e36-0474-4f41-82b3-b09cb513c24b" />

[On November 15, 2024, Mosaic announced that it ended production of their Palette 3 and Palette 3 Pro line up in favor of moving this technology into their other products.](https://blog.mosaicmfg.com/blog-mosaic-manufacturing/a-new-chapter-for-palette-transitioning-to-the-element-and-array-platforms) At the time of writing, most of their stock is out and so can only be found used. While parts are still available, software remains lacking on these device. Mosaic offers their Canvas slicer for people to use alongside the Palette 3; however, it is tame compared to the advances made in slicer algorithms and options available such as PrusaSlicer and OrcaSlicer. An initiative exists that had made efforts to make the Palette 3 compatible with these slicers through P2PP, but has not seen much development since (and has only recently started picking up steam due to the codebase disappearing for a short time).

Due to this, documentation is needed as a way for users to be able to still use the Palette 3 should Mosaic also end support for the device. This documentation will detail methods to gain access to the Palette 3 as well as explain how the Palette 3 operations.

# Documentation Layout
***
Documentation will be listed in the Wiki primarily. In order for you to be able to be able to extend the operability of the Palette 3, there are things you need to do first. In categories, you will find on the Wiki:

1. Gaining access to Palette 3
2. Understanding how software on the Palette 3 works
3. How to not break the Palette 3 software

In later topics, this documentation will also demonstrate the inner workings of the Palette 3 to the best of my ability. These include:

4. In depth descriptions on code in Palette 3
5. Essential software to control the Palette 3
6. Enabling serial piping directly to Palette 3's MCU
7. Interoperability with Klipper

Feel free to go into Discussions if there are any questions on these topics.
