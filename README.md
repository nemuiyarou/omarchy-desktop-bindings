# Desktop enhanced bindings

A set of bindings for more easily swapping windows and tiling with the super, ctrl, and alt keys - Add numpad support for those of us with full sized keyboards and an aversion to a mouse.

Includes a VSCODE Super+V keybind that launches code in X11 to make certain plugins more accessible, and adds a shift passthrough to enable shift dragging into Cline, Roocode etc.

## Tiling Changes in Desktop Enhanced

Here's a summary of the keybinding changes in the `desktop-enhanced` set compared to the standard configuration:

### Added

*   **Relative Workspace Navigation:**
    *   `SUPER CTRL + Right/Left`: Navigate to the next or previous workspace.
    *   `SUPER CTRL + Down`: Switch to an empty workspace.
*   **Move Window to Relative Workspace:**
    *   `SUPER CTRL ALT + Right/Left`: Move the active window to the next or previous workspace.
*   **Numpad Workspace Control:**
    *   `SUPER + Numpad keys`: Switch to workspaces 1-10.
    *   `SUPER CTRL + Numpad keys`: Move the active window to workspaces 1-10.
*   **Arrow-based Resizing:**
    *   `SUPER ALT + Arrow keys`: Resize the active window.

### Changed

*   **Close Window:** Changed from `SUPER + W` to `SUPER + Q`.
*   **Toggle Floating:** Changed from `SUPER + V` to `SUPER + W`.

# Making your own binding set

You can add your own binding sets to `~/.config/omarchy/bindings`. Just copy one of the existing ones as a base, then tweak to your delight. As long as your binding set is inside that folder, it'll be included in the binding selection menu.

A binding set is a directory that contains at least the following files:

*   `metadata.json`: A file containing information about your binding set, such as its name, author, and description.
*   `applications.conf`: A file containing keybindings for launching applications.
*   `system.conf`: A file containing keybindings for system actions, like taking screenshots or controlling volume.
*   `tiling.conf`: A file containing keybindings for window management, such as moving focus or switching workspaces.

## Distributing your binding set

If you want to distribute your binding set so others can use it, you need to put it on a public git server, like GitHub. Then people can install it using `Install > Bindings` in the Omarchy menu using that URL. It's recommended that you follow the naming convention of `omarchy-[binding-set-name]-bindings`, as the binding set will show correctly as just `[binding-set-name]` in the binding selection menu after installation.

You can have your binding set added to the extra bindings page by pinging @dhh on the #omarchy Discord.