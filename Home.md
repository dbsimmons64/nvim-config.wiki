
Certainly! Here’s the response in markdown format:

Matching an Exact Word in Neovim’s Telescope
To match an exact word in your search results with Neovim's Telescope, you can use Lua-style regex patterns with \b, which represents a word boundary. Here’s how to perform an exact word search in various contexts:

1. Searching for an Exact Word in Telescope’s Built-in Pickers
To search for an exact word using Telescope, you can type \bword\b in the search prompt. For example, to search for the exact word elixir:

css
Copy code
\bword\b
Here’s how to do it with specific Telescope pickers:

File Search (Live Grep):

lua
Copy code
:Telescope live_grep default_text="\\belixir\\b"
The \\b escapes the backslashes, which are needed for word boundaries in Lua regex.

Find Files (Using Search Prompt): If you’re already in a Telescope search window, type \belixir\b directly into the search prompt.

2. Custom Mapping for Exact Word Search
If you want to frequently perform exact word searches, you can set up a custom keybinding in your init.lua to automatically add the word boundary pattern around your search term. Here’s an example:

lua
Copy code
vim.api.nvim_set_keymap('n', '<leader>we', [[:Telescope live_grep default_text="\\b"]], { noremap = true, silent = true })
This example maps <leader>we to open Telescope’s live_grep with the starting boundary \\b so you can enter your word and have an exact match.

3. Using Literal Search Mode with grep_string
If you only need to search for an exact word that is currently under the cursor, grep_string will perform a literal search for the word as-is:

lua
Copy code
:Telescope grep_string search='word'
This command performs a literal (non-fuzzy) search on the specified word.

Summary
Use \bword\b in the Telescope prompt to specify exact word boundaries in your searches.
Use :Telescope grep_string search='word' for a literal search on a specific word.