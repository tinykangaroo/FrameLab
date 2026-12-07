# FrameLab user guide

FrameLab helps you make photo booth template overlays on Windows. This guide describes the current V3 development build; screens may differ slightly from older screenshots.

## Getting started

1. Download the current Windows x64 portable EXE from [Releases](https://github.com/tinykangaroo/FrameLab/releases).
2. Save the EXE in a convenient folder and open it. The current distribution does not use an installer.
3. Choose **Continue in Trial Mode** to evaluate FrameLab. Trial exports include a watermark and the trial is for evaluation only; it is not licensed for commercial use. See the [software licence terms](LICENSE.md).
4. To purchase a licence, contact [support](mailto:hello@lovelylensbooth.com?subject=FrameLab%20licence%20enquiry) and provide the device ID displayed in the activation window. After payment is arranged, you will receive an activation key for that device.
5. Copy the entire key, open FrameLab, click **Trial** if the activation window is closed, paste the key and select **Activate License**. The key is long and case-sensitive, so copying and pasting is recommended.

The current executable is unsigned, so Windows may show a reputation or security warning. Use the official download page and contact support if you are unsure about a file.

## Start a design

Open the **Design** tab. Its sections start closed; click a heading to expand it. Choose **Quick Sizes** to start with a common format, or open **Templates → Browse Template Gallery** to explore designs. Search or filter by occasion, style and colour, then choose a design to open it.

Switching templates or quick sizes replaces the current canvas. FrameLab warns you if your project has unsaved changes. Save it first if you want to keep it.

## Arrange photo areas

Select **Photo Area** on the toolbar. Drag the area to move it and use its handles or the properties panel to change its size and appearance. Add more areas as needed. The checkerboard in the editor indicates the photo opening: the exported PNG is transparent there.

## Add text and artwork

- Choose **Text**, select it on the canvas and edit the wording, font, size, colour and effects in the properties panel.
- Choose **Overlay** to add an image such as a logo or decoration. Select it to move, resize or adjust its properties.
- Use **Background** to add a background image.
- Open the **Layers** tab to select, reorder or hide elements. Use the toolbar alignment and grid controls to help position them.

Text and photo areas in the newer gallery designs can be edited separately. Their decorative artwork is part of the background and can be replaced as a whole.

The Fonts panel marks 13 bundled families **OFFLINE**. They are available without a connection, including at an event. Other fonts can still load online or from fonts installed on the computer. FrameLab warns before export if it cannot find a font used by the design; choosing to continue may use a substitute. Some characters or font styles can also use a fallback, so check the finished design.

## Save, reopen and reuse

Click **Save**, choose a location and save your editable project as a `.framelab` file. Use **Open** to return to it later. Keep the project file even after exporting a PNG: the PNG is the finished image, whereas the project keeps editable elements.

To reuse a design, open **Design → Templates**, click **Save as My Template** and give it a name. In **Browse Template Gallery**, choose **My Templates** from the occasion filter to find it. To remove one, click **Remove from My Templates** and confirm. Built-in designs are not removed.

You can opt in to **Automatically save a recovery copy** in the Templates section. When enabled, FrameLab checks for unsaved changes every 30 seconds and offers a recovery copy at a later start if one is available. Continue to save projects and back them up: recovery is not a replacement for a project backup.

## Preview and export

1. Click **Preview** to inspect your layout.
2. Click **Export**, choose a filename and select a mode.
3. Export the PNG and check it in your booth software before an event. Trial exports carry a watermark.

**Digital** exports at the canvas pixel dimensions; **Print** currently exports at twice the canvas width and height. Confirm the dimensions required by your printer and booth software.

### Using the PNG in LumaBooth

Import the exported PNG into LumaBooth, then position the booth's photo markers to line up with FrameLab's transparent photo areas. Arrange the PNG behind the images as appropriate for your layout. Run a test capture and print or digital preview before the event.

## Backing up personal templates and settings

Save copies of `.framelab` projects and exported artwork in your normal backup location. Personal templates and optional recovery data are stored locally under the FrameLab application data folder, normally `%APPDATA%\frame-lab` on Windows. The `personal-templates` folder contains saved templates; `framelab-recovery.json` is the recovery copy when enabled. Application settings and activation are also stored locally. Back up the application data folder before changing computers or reinstalling Windows, and contact support for help with licence transfer.

Do not share licence keys or personal event data in public issue reports.

## Troubleshooting

- **I can see a watermark:** the app is in trial mode. Enter your purchased activation key or contact support. Make sure the entire key was copied and that it was issued for the device ID shown in this copy of FrameLab.
- **My photos do not line up:** check the canvas size and reposition the LumaBooth photo markers over the transparent openings. Test the PNG in your booth software.
- **A font looks different offline:** choose a font marked **OFFLINE**, reconnect to load an online font, or install the font on the computer if permitted by its licence. Check your final design before an event.
- **My template is missing:** use the gallery's **My Templates** filter and check that you are using the same Windows profile and application data.
- **A project will not open:** check that you selected the original `.framelab` file, not the exported PNG. Keep the original file and contact support.

For help, email [hello@lovelylensbooth.com](mailto:hello@lovelylensbooth.com?subject=FrameLab%20support). See [third-party notices](THIRD_PARTY_NOTICES.md) for Electron and Chromium licence information.
