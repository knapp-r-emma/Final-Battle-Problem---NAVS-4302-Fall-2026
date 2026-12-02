# Final Battle Problem – Moldova (NAVS 4302, Fall 2026)

Browser-based wargame for the NAVS 4302 final battle problem. The whole app is a single file, `index.html`, served with GitHub Pages.

## Running a game

1. **White Cell (instructor):** open the site, enter your name, choose **White Cell**, and click **Host / resume game**. Keep that browser tab open for the whole class. Use **Copy join link** in the header to share the game.
2. **Players:** open the join link (or the site plus the 4-letter game code), enter your name, choose **Blue Cell** or **Red Cell**, and click **Join game**.
3. Additional instructors can join with **White Cell** and the game code.

No passwords are used: everyone with the link signs in to exactly one cell, and each cell only sees its own plans until White Cell ends a move and reveals results. Use **Sign out** in the header to switch cells on a shared computer.

Players connect peer-to-peer through PeerJS, so every device needs internet access.
