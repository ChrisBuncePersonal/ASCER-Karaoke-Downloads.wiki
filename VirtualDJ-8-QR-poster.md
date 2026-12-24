# Show the ASCER QR poster in VirtualDJ 8

Use a Sampler pad to put the QR poster on the audience screen between singers. Press the same pad again when the next karaoke video is ready.

## Set up the Sampler pad

1. In ASCER Karaoke, open **Request screen → Save JPEG…** and save the poster. Use the poster from the computer running the show so the QR code opens its request page. [ASCER request screen setup](https://github.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/wiki#set-up-the-qr-screen)
2. In VirtualDJ, open **Video** in the centre mixer. Click the large **Master Video** preview to open the video output. Drag the output window onto the audience display and double-click that window if you want it full-screen. [VirtualDJ 8 video mixer](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=26)
3. Open **Sampler** in the browser's **SideView**. Click the bank name and choose **New…** to create a bank with empty pads. Give it a name such as **Karaoke QR**. [VirtualDJ 8 Sampler banks](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=39)
4. Put File Explorer and VirtualDJ side by side. Drag the JPEG from File Explorer onto an empty Sampler pad. [VirtualDJ support instructions for dropping images onto pads](https://virtualdj.com/forums/221776/VirtualDJ_Technical_Support/How_do_you_set_up_pictures_or_a_video_clip_to_play_when_a_sample_is_triggered.html)

![VirtualDJ 8 Sampler with the bank selector at the top and empty pads in the right column](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/virtualdj8/sampler-pads.png)

*VirtualDJ 8 Sampler in pad view. The bank name is above the grid. Screenshot from the [VirtualDJ 8 User’s Guide, page 39](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=39).*

## Show and hide the poster between singers

1. Open the Sampler options at the top right of the panel and choose **trigger mode → on/off**. [VirtualDJ 8 trigger modes](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=40)
2. Press the QR pad once to show the poster. Before starting the next singer, press the same pad again to clear it and return to the karaoke video.
3. If the poster disappears by itself, open **Sampler Editor** for that pad, set **Mode** to **Loop** and save. [VirtualDJ 8 Sampler Editor](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=73)

![VirtualDJ 8 Sampler options with trigger mode expanded and on/off checked](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/virtualdj8/sampler-on-off.png)

*Choose **on/off**, the first item in the submenu. Screenshot from the [VirtualDJ 8 User’s Guide, page 40](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=40).*

## Use deck 4 for the poster

If your VirtualDJ setup already shows the JPEG when you load it on **deck 4**, you can use that setup with the four-deck **Video** mixer.

1. Keep the poster on **deck 4** and load karaoke on a left-hand deck. Set the right video assignment to **4** and the left assignment to your karaoke deck.
2. Move the **video crossfader** right for the poster and left for the karaoke. Turn off **LINK** if you want the video crossfader to operate independently of the audio. VirtualDJ’s 8.1 support forum recommends the Sampler when a JPEG won't load on a deck. [VirtualDJ 8 video crossfader](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=28) · [VirtualDJ 8.1 image support](https://virtualdj.com/forums/207891/VirtualDJ_8.1_Technical_Support/JPG_as_Video_-_NOT_SLIDESHOW.html)

![VirtualDJ 8 video crossfader with numbered deck selectors on either side and LINK beside the right selectors](https://raw.githubusercontent.com/ChrisBuncePersonal/ASCER-Karaoke-Downloads/main/guide/images/virtualdj8/video-crossfader.png)

*The right-hand **4** is at the bottom right of the selector. Screenshot from the [VirtualDJ 8 User’s Guide, page 28](https://virtualdj.com/documents/Manuals/VirtualDJ8_User_Guide.pdf#page=28).*
