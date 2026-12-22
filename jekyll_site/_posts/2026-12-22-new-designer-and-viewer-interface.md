---
layout: post
title: "A New Interface for the Report Designer and Viewer"
date: 2026-12-22
description: "The 27.x report designer, viewer and map editor get a ribbon, document tabs and light and dark themes on Windows, macOS and Linux."
comments: true
enable_syntax_highlighting: true
---

The report designer has a new interface. The menus, bitmap toolbars and child windows are gone, replaced by a ribbon, document tabs and a properties panel you can read. It comes in light and dark, and it runs on Windows, macOS and Linux.

![The report designer with a ribbon, a sales report on the design surface and a properties panel]({{ site.baseurl }}/assets/images/designer-ui/designer-light.webp)

It is part of the 27.x alphas and replaces the old layout completely. Your RDL files don't change.

---

## Designing reports

- **A ribbon in place of about a hundred menu items.** Home, Insert, Layout, Data and View hold the commands. The keyboard shortcuts you know still work.
- **Field names you can read.** The design surface shows `[Revenue]` and `[Sum(Orders)]` where it used to show the full expression. This only changes what is drawn, and you can switch back to full expressions on the View tab.
- **Common properties first.** The panel on the right opens on the settings people change most: value, font, alignment, fill, border and visibility. **All** has the complete list.
- **Tabs for open reports**, with Save, Undo and Redo always visible beside them.
- **Light and dark**, switched with one click. The page stays white in both, so what you see still matches the printed report.

![The report designer in its dark theme]({{ site.baseurl }}/assets/images/designer-ui/designer-dark.webp)

The report wizard now shows its steps, so you can tell how far along you are:

![The report wizard on step five of seven, Grouping]({{ site.baseurl }}/assets/images/designer-ui/wizard.webp)

---

## Reading reports

![The report reader showing a sales report with a parameter bar]({{ site.baseurl }}/assets/images/designer-ui/reader-light.webp)

The reader has the same ribbon and tabs. The viewer inside it, which is also the control you embed, has:

- page thumbnails, off until you turn them on
- progress and a Cancel button inside the viewer, not in a separate dialog
- a clear message when a report needs a parameter or can't be run, with the reason and a button to copy the details

The map file designer gets the same treatment, with a list of shapes that follows the selection.

![The map file designer with a list of shapes and a map of sales regions]({{ site.baseurl }}/assets/images/designer-ui/map-light.webp)

---

## If you embed the viewer

The viewer control can now have its own theme, separate from the rest of your application:

```csharp
using Majorsilence.Reporting.RdlViewer;

var viewer = new RdlViewer { Dock = DockStyle.Fill };
viewer.UseTheme("Modern Dark");
Controls.Add(viewer);

await viewer.SetSourceFile(new Uri(pathToReport));
```

If you never call `UseTheme`, the viewer keeps following your application's theme. A few things behave differently, so check these when you upgrade from an earlier 27.x alpha:

- `ShowWaitDialog` is off by default. Turn it on to get the old wait dialog back.
- A malformed report shows an error in the viewer where it used to throw. A missing file still throws.
- Cancel returns at once and discards the result. It doesn't stop a query that is already running on your database.
- `ChromeColors.FromToken` takes `System.Drawing.Color`, not `SKColor`. Code that calls it needs a small change.

---

## How it runs on three operating systems

The designer has been a WinForms application since before this project forked it in 2011. It still is, in the way that matters: forms, controls and event handlers in C#. What changed is the toolkit underneath. It is built on [Majorsilence.Forms](https://forms.majorsilence.com), an open-source library that provides the WinForms programming model on Windows, macOS and Linux.

If you have a WinForms application of your own, the [Majorsilence.Forms post about this work](https://forms.majorsilence.com/blog/2026/12/22/a-winforms-report-designer-gets-a-ribbon-everywhere/) covers the ribbon, the themes and the bugs we met on the way.

---

## Try it

Download the designer from the [releases page](https://github.com/majorsilence/Reporting/releases), or run it from source with the .NET 10 SDK:

```bash
git clone https://github.com/majorsilence/Reporting.git
cd Reporting
dotnet run --project ReportDesigner -f net10.0
```

This is alpha software. Keep a copy of reports you care about, and tell us what you find in [Discussions](https://github.com/majorsilence/Reporting/discussions) or [Issues](https://github.com/majorsilence/Reporting/issues).
