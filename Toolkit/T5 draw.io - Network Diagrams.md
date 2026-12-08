# T5 · draw.io: Network Diagrams

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | With [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) (Task 5: your first diagram) and [0N1](../0%20-%20Trainee/0N1%20How%20Networks%20Work.md). Your diagram goes into the lab README in 0O1 and 0X |
| **Time** | 45–60 minutes |
| **You will need** | Your host. Your lab's IP plan (0C1, 0L1) |

## Why this tool

"Can you draw it?" is one of the most common questions in IT. A good diagram explains a network in ten seconds, and a bad one confuses everyone. Several lessons ask you for a diagram of your lab. This guide shows how to draw one that an admin can read at a glance, and how to keep it **editable** and visible on GitHub.

**draw.io** is a free diagram editor, used widely for network and system diagrams. It runs in the browser at [app.diagrams.net](https://app.diagrams.net/) or as a desktop app, and your diagrams stay in your own files.

### What you will have at the end

- draw.io installed (or ready in your browser).
- A **network diagram of your lab** that follows simple conventions: names, IPs, networks, legend.
- The diagram saved as an **editable SVG**: one file that GitHub and Obsidian show as an image, and draw.io opens for editing.

---

## Step 1: Install or open

- **Desktop app** (recommended, works offline): from the official releases page, [github.com/jgraph/drawio-desktop/releases](https://github.com/jgraph/drawio-desktop/releases). Windows: the `.exe` installer. macOS: the `.dmg` for your chip. Linux: `.deb`, `.rpm` or AppImage.
- **Browser:** [app.diagrams.net](https://app.diagrams.net/). When it asks where to save, choose **Device** so files stay on your computer.

## Step 2: Choose the right file format

**File → Save as**, and pick a format:

| Format | What it is | Use it for |
|---|---|---|
| `.drawio` | draw.io's own file | Diagrams only you edit |
| **`.drawio.svg`** | An **SVG image with the diagram embedded** | **Your lab diagrams.** GitHub, Obsidian and browsers show it as an image; draw.io opens it for editing. One file, never out of date |
| `.drawio.png` | A PNG image with the diagram embedded | The same idea when you need a PNG |
| Export → PNG or PDF | A plain picture | Slides (the 0X presentation), emails |

Save your lab diagram as **`lab-network.drawio.svg`** in your notes' `Lab/` folder ([T2](T2%20Obsidian%20-%20Your%20Lab%20Notebook.md)), and show it in `Lab/Network.md` with `![Lab network](lab-network.drawio.svg)`.

## Step 3: Add network shapes

1. In the left panel, click **+ More Shapes** (bottom).
2. Tick **Networking** (and **Cisco** or **Citrix** if you like their style). **Apply**.
3. Use the **search box** above the shapes: type `router`, `server`, `firewall`, `cloud`, `laptop`.

## Step 4: Draw your lab, with conventions

Draw the network from 0C1 and 0L1: your host, the VirtualBox NAT, the Host-only network, and each VM. Follow these rules, which are the same ones used for real company diagrams:

| Rule | How |
|---|---|
| **Networks are containers** | Draw each network as a rectangle (no fill, or a light one) with its **name and CIDR**: `Host-only · 192.168.56.0/24`, `NAT · 10.0.2.0/24` |
| **Every device has a label** | Name, then IP, then role: `lab-ubu-01` / `192.168.56.10` / `Ubuntu Server · SSH` |
| **Lines mean connections** | A line from a device to the network it's attached to. Label it with the interface if it helps (`enp0s8`) |
| **The internet is a cloud** | At the top. Traffic flows top (outside) to bottom (inside) |
| **Colours have a meaning, explained in a legend** | For example: blue = Host-only, grey = NAT, orange = internet. Add a small legend box |
| **A title box** | Title, date, version (`v1, 2026-12-08`) in a corner. Diagrams get old: the date tells readers how old |
| **One idea per page** | Physical layout and IP addressing are different diagrams. Use **pages** (tabs at the bottom) instead of one crowded drawing |

Keep it simple: a diagram with 8 clear boxes beats one with 30 pretty icons.

## Step 5: Keep it up to date

- Every time you add a VM or change an address, update the diagram **in the same session**, and change the version and date.
- Mention the change in your daily log or the README's change log (T2).
- In 0O1 and 0X, the diagram goes into your `homelab` repository: upload the `.drawio.svg` file, and GitHub shows it in the README.

---

## Check that it works

- [ ] `lab-network.drawio.svg` opens in draw.io for editing, **and** shows as an image in Obsidian or a browser.
- [ ] Every VM has a name, IP and role; every network has a name and CIDR.
- [ ] The diagram has a legend and a title box with a date.
- [ ] Someone who hasn't seen your lab can tell you, from the diagram alone, how to reach `lab-win-01` from your host.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `Ctrl+D` | Duplicate the selected shape: draw one VM, then copy it for the next |
| Hold `Alt` while dragging | Moves a shape without snapping to the grid |
| **Arrange → Align / Distribute** | Lines up shapes neatly |
| **Edit Style** (`Ctrl+E`) | The style of one shape as text: copy it to other shapes for a consistent look |
| **Layers** (`Ctrl+Shift+L`) | Put IP labels on their own layer and hide them for a simpler version |
| **Extras → Edit Diagram** | The whole diagram as XML text |
| **Arrange → Insert → Advanced → Mermaid** | Create a diagram from text. GitHub can also draw **Mermaid** diagrams directly from a code block in Markdown |
| **Draw.io Integration** extension for VS Code ([T4](T4%20VS%20Code%20-%20Your%20Editor%20for%20Scripts%20and%20Configs.md)) | Edit `.drawio.svg` files inside VS Code |

### Fun facts

- **The "internet cloud" is older than the internet.** Telephone engineers drew a cloud for "the network we don't control" long before the internet existed. "Cloud computing" got its name from that symbol.
- **draw.io's source code is public** on GitHub, and the app doesn't need an account: diagrams are saved wherever you choose, not on draw.io's servers.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "Can you draw your current network?" (often at a whiteboard) | Draw it the same way as in your lab: the internet at the top, networks as boxes with their CIDR, devices with name and IP, then explain the path of one connection. "In my lab documentation, I keep this diagram as an editable SVG in the README, versioned and dated." |
| "How do you document a network?" | "A diagram with networks, addresses and the key devices, plus an inventory table and an IP plan, all kept next to each other and updated together. A diagram without a date is a diagram nobody trusts." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| The `.drawio.svg` shows as an image but draw.io opens it empty | It was saved with **Export → SVG** without *Include a copy of my diagram*. Save it again with **File → Save as → Editable vector image** |
| GitHub doesn't show the image | Wrong path or file name in the Markdown link (case matters on GitHub), or the file wasn't uploaded |
| Text looks different on GitHub | Fonts: use standard fonts (Helvetica, Arial). Text with **Formatted Text** in SVG can show differently in some viewers |
| The diagram is a mess | Too much on one page. Split into pages, use **Arrange → Align**, and remove decorations |
| Lines move strangely when you move a shape | Connected lines follow their shapes. Use **Waypoints** in the line's style, or connect to specific points on the shape |

## Official documentation

- [draw.io](https://www.drawio.com/) · [Documentation](https://www.drawio.com/docs/) · [Getting started](https://www.drawio.com/docs/getting-started/) · [Desktop app releases](https://github.com/jgraph/drawio-desktop/releases) · [draw.io in the browser](https://app.diagrams.net/)
- [Save file formats (editable SVG and PNG)](https://www.drawio.com/docs/manual/editor/save-file-formats/) · [Export](https://www.drawio.com/docs/manual/export/) · [Shapes](https://www.drawio.com/docs/manual/shapes/) · [Insert shapes](https://www.drawio.com/docs/manual/insert/insert-shapes/) · [Connectors](https://www.drawio.com/docs/manual/connectors/) · [Layers](https://www.drawio.com/docs/manual/layers/) · [Working offline](https://www.drawio.com/docs/manual/editor/offline/)
- [Best practice: consistent diagrams](https://www.drawio.com/docs/best-practice/consistent-diagrams/) · [Diagrams in GitHub](https://www.drawio.com/docs/integrations/github/) · [Diagrams in VS Code](https://www.drawio.com/docs/integrations/embed-diagrams-vscode/)
