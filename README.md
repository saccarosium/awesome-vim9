<div align=center>

<img src="assets/vim-logo.svg" alt="Vim Logo" width="120" height="120">

# Awesome-Vim9

Welcome to Awesome Vim9, a community-driven list of useful vim9script powered plugins, utilities, and libraries. Legacy vimscript plugins are not listed here.

To submit a new plugin read [CONTRIBUTING.md](./CONTRIBUTING.md) first.

</div>


---

- [AI](#ai)
- [Color Scheme](#color-scheme)
- [Command Execution](#command-execution)
- [Completion](#completion)
- [Editing](#editing)
- [File Management](#file-management)
- [Fuzzy Finding](#fuzzy-finding)
- [Games](#games)
- [Guides](#guides)
- [Integrations](#integrations)
- [Language Server Protocol](#language-server-protocol)
- [Libraries](#libraries)
- [Markdown](#markdown)
- [Miscellaneous](#miscellaneous)
- [Motion](#motion)
- [Plugin Management](#plugin-management)
- [Quickfix](#quickfix)
- [Statusline](#statusline)
- [UI](#ui)
- [Vim Internal](#vim-internal)
- [Vim9 Script](#vim9-script)
- [Vimrc](#vimrc)
- [Writing](#writing)

---


## AI

|     |     |     |
| --- | --- | --- |
| [dfhx5694/akari.vim](https://github.com/dfhx5694/akari.vim) | LLM plugin for Vim9 | ⭐1 |
| [DanBradbury/copilot-chat.vim](https://github.com/DanBradbury/copilot-chat.vim) | Copilot Chat for Vim | ⭐136 |
| [ShayHill/vim9-agent-context](https://github.com/ShayHill/vim9-agent-context) | Yank e.g., 'path/to/file#L24L66' to the system clipboard. | ⭐0 |
| [greeschenko/vim9-ollama](https://github.com/greeschenko/vim9-ollama) | Local driven AI assistent plugin written in the cutting-edge Vim9 script and powered by ollama | ⭐15 |
| [russt/vimgem](https://github.com/russt/vimgem) | Explore AI models from your trusty Vim editor. | ⭐2 |

## Color Scheme

|     |     |     |
| --- | --- | --- |
| [micdzu/aalto.vim](https://codeberg.org/micdzu/aalto.vim) |  A Vim (v9) colorscheme where structure becomes visible — and everything else fades away.  | ⭐2 |
| [DanBradbury/tokyonight.vim](https://github.com/DanBradbury/tokyonight.vim) | Tokyo Night for mainline Vim, written in Vim9 script. Includes Night, Storm, Moon, and Day. | ⭐0 |
| [mao-yining/vim-catppuccin](https://codeberg.org/mao-yining/vim-catppuccin) | 🧋 Soothing pastel theme for Vim  | ⭐1 |
| [zhixiao-zhang/vim-light-pink](https://github.com/zhixiao-zhang/vim-light-pink) | A vim color scheme reproduction of a vscode theme. | ⭐0 |

## Command Execution

|     |     |     |
| --- | --- | --- |
| [hahdookin/miniterm.vim](https://github.com/hahdookin/miniterm.vim) | Simple Vim9 toggle-terminal manager | ⭐24 |
| [habamax/vim-shout](https://github.com/habamax/vim-shout) | Run and Capture Shell Command Output in Vim | ⭐30 |
| [ShayHill/vim9-scratchterm](https://github.com/ShayHill/vim9-scratchterm) | Define a command, ScratchTerm, that creates a new terminal buffer and marks it as a scratch buffer. This allows us to kill all scratch terminals in the current view with a single function. | ⭐12 |
| [sevehub/vim9lua](https://github.com/sevehub/vim9lua) | This Vim9Script plugin allows users to execute the contents of the current buffer as a Lua script using Windows PowerShell. It provides a way to test and run Lua code directly from Vim, enhancing the development workflow for Lua programmers.  | ⭐0 |

## Completion

|     |     |     |
| --- | --- | --- |
| [jessepav/vim-camelcomplete](https://github.com/jessepav/vim-camelcomplete) | Vim 9 plugin to complete CamelCase, snake_case and dash-words identifier abbreviations. | ⭐4 |
| [mityu/vim-wispath](https://github.com/mityu/vim-wispath) | A path completion script written in Vim9 script. | ⭐6 |
| [girishji/vimcomplete](https://github.com/girishji/vimcomplete) | Async autocompletion for Vim. | ⭐180 |
| [girishji/vimsuggest](https://github.com/girishji/vimsuggest) | Auto-completion for Vim's command-line. | ⭐53 |

## Editing

|     |     |     |
| --- | --- | --- |
| [Eliot00/auto-pairs](https://github.com/Eliot00/auto-pairs) | Vim9 auto pairs plugin | ⭐23 |
| [nda-cunh/SupraComment](https://github.com/nda-cunh/SupraComment) | Vim9 commenting plugin inspired by VS Code’s Ctrl + / behavior. | ⭐1 |
| [ubaldot/vim-highlight-yanked](https://github.com/ubaldot/vim-highlight-yanked) | Highlight yanked text for Vim9 in less than 100 lines of code. | ⭐14 |
| [ubaldot/vim-op-surround](https://github.com/ubaldot/vim-op-surround) | Vim9 surround!  | ⭐6 |
| [ubaldot/vim-writegood](https://github.com/ubaldot/vim-writegood) | Check your English prose in Vim.  | ⭐2 |
| [nda-cunh/vim9-autopairs](https://github.com/nda-cunh/vim9-autopairs) | Vim9 auto pairs plugin | ⭐4 |
| [Coacher/vim9-buckler](https://github.com/Coacher/vim9-buckler) | Vim9 plugin that maintains a consistent yank history through registers | ⭐4 |
| [Coacher/vim9-cutlass](https://github.com/Coacher/vim9-cutlass) | Vim9 plugin that adds a 'cut' operation separate from 'delete' | ⭐3 |
| [ShayHill/vim9-socialfmt](https://github.com/ShayHill/vim9-socialfmt) | Emulate formatted text for LinkedIn, X, Facebook, and more. | ⭐1 |

## File Management

|     |     |     |
| --- | --- | --- |
| [jarkko/oulu.vim](https://codeberg.org/jarkko/oulu.vim) | *No description provided.* | ⭐2 |
| [ycm/poplar.vim](https://github.com/ycm/poplar.vim) | Popup filetree and pinned files for vim9 | ⭐24 |
| [nda-cunh/SupraTree](https://github.com/nda-cunh/SupraTree) | A tree for vim | ⭐1 |
| [nda-cunh/SupraWater](https://github.com/nda-cunh/SupraWater) | 🌊 Vim9script plugin File-Manager like nvim-oil | ⭐4 |
| [habamax/vim-dir](https://github.com/habamax/vim-dir) | Vim file manager | ⭐78 |
| [saccarosium/vim-netrw-salad](https://github.com/saccarosium/vim-netrw-salad) | A delicious salad to go with your beloved netrw. | ⭐2 |
| [ubaldot/vim-open-recent](https://github.com/ubaldot/vim-open-recent) | Open recent files from a popup menu. Written in Vim9.  | ⭐3 |

## Fuzzy Finding

|     |     |     |
| --- | --- | --- |
| [vim-fuzzbox/fuzzbox.vim](https://github.com/vim-fuzzbox/fuzzbox.vim) | Modern fuzzy finder for Vim with minimal dependencies | ⭐167 |
| [hahdookin/minifuzzy.vim](https://github.com/hahdookin/minifuzzy.vim) | Simple Vim9 fuzzy finder wrapper utilizing Vim9's built-in fuzzy finding capability | ⭐12 |
| [girishji/scope.vim](https://github.com/girishji/scope.vim) | Minimal, fast, and extensible fuzzy finder. | ⭐89 |
| [bfrg/vim-fzy](https://github.com/bfrg/vim-fzy) | Run fzy asynchronously in a Vim (popup) terminal-window | ⭐17 |
| [ubaldot/vim-poptools](https://github.com/ubaldot/vim-poptools) | Exploit popups as much as you can! | ⭐19 |

## Games

|     |     |     |
| --- | --- | --- |
| [yegappan/battleship](https://github.com/yegappan/battleship) | Battleship game for Vim | ⭐12 |
| [nda-cunh/Crumble.vim](https://github.com/nda-cunh/Crumble.vim) | Crumble the buffer you're looking at. | ⭐0 |
| [yegappan/game2048](https://github.com/yegappan/game2048) | Game 2048 implemented using Vim9script | ⭐2 |
| [yegappan/minesweeper](https://github.com/yegappan/minesweeper) | Minesweeper game using Vim9script | ⭐1 |
| [yegappan/nonogram](https://github.com/yegappan/nonogram) | Nonogram game written in Vim9script | ⭐3 |
| [yegappan/number-puzzle](https://github.com/yegappan/number-puzzle) | Sliding number puzzle game written in Vim9script | ⭐3 |
| [yegappan/snake](https://github.com/yegappan/snake) | Snake Game in Vim9script | ⭐3 |
| [nda-cunh/SupraPacman](https://github.com/nda-cunh/SupraPacman) | vim9.1 plugin for playing to pacman in vim | ⭐11 |
| [nda-cunh/SupraSnake](https://github.com/nda-cunh/SupraSnake) | a vim9script plugin for Add a SnakeGame ! | ⭐3 |
| [yegappan/tetris](https://github.com/yegappan/tetris) | Tetris game in Vim9script | ⭐2 |
| [yegappan/tic-tac-toe](https://github.com/yegappan/tic-tac-toe) | Tic-Tac-Toe game in Vim9script | ⭐3 |

## Guides

|     |     |     |
| --- | --- | --- |
| [ShayHill/article_install_vim_in_windows](https://github.com/ShayHill/article_install_vim_in_windows) | This guide will start from a stock Windows 11 install and take you all the way to a Python development environment with completion, snippets, LSPs, debugging, AI, etc. | ⭐21 |
| [yegappan/design-patterns](https://github.com/yegappan/design-patterns) | Design patterns in Vim9script | ⭐12 |

## Integrations

|     |     |     |
| --- | --- | --- |
| [noscript/bazel.vim](https://github.com/noscript/bazel.vim) | Google Bazel integration for Vim | ⭐5 |
| [gh-tui-tools/gh-review.vim](https://github.com/gh-tui-tools/gh-review.vim) | 🧐 Review GitHub PRs in Vim 9.0+ | ⭐12 |
| [DanBradbury/github-actions.vim](https://github.com/DanBradbury/github-actions.vim) | Interact with GitHub Actions in vim | ⭐2 |
| [mao-yining/gv.vim](https://github.com/mao-yining/gv.vim) | A git commit browser in Vim. Rewrite in vim9script. Require vim-fugitive | ⭐1 |
| [gcanat/texpresso.vim9](https://github.com/gcanat/texpresso.vim9) | vim mode for texpresso | ⭐2 |
| [bfrg/vim-cmake-help](https://github.com/bfrg/vim-cmake-help) | View CMake Documentation inside Vim | ⭐8 |
| [ubaldot/vim-conda-activate](https://github.com/ubaldot/vim-conda-activate) | Activate Conda environments in Vim. | ⭐18 |
| [habamax/vim-curl](https://github.com/habamax/vim-curl) | Simple curl wrapper for vim to work with REST API | ⭐7 |
| [ubaldot/vim-git-box](https://github.com/ubaldot/vim-git-box) | A tiny Vim plugin for everyday git operations, inspired by lazygit | ⭐2 |
| [habamax/vim-ii](https://github.com/habamax/vim-ii) | IRC with suckless Irc it (ii) and vim | ⭐14 |
| [bfrg/vim-jqplay](https://github.com/bfrg/vim-jqplay) | Run jq interactively in Vim | ⭐125 |
| [ubaldot/vim-manim](https://github.com/ubaldot/vim-manim) | Render your manim-ations from Vim. | ⭐6 |
| [ubaldot/vim-microdebugger](https://github.com/ubaldot/vim-microdebugger) | A tiny plugin on top of Termdebug for remote debugging (docker, MCUs, etc) | ⭐6 |
| [ubaldot/vim-replica](https://github.com/ubaldot/vim-replica) | The ultimate REPL! | ⭐31 |
| [mao-yining/vim-signify](https://codeberg.org/mao-yining/vim-signify) | ➕ Show a diff using Vim its sign column. | ⭐1 |
| [wolandark/vimdict](https://github.com/wolandark/vimdict) | A Simple Wrapper Over The Dict CLI Utility For Vim9 | ⭐4 |

## Language Server Protocol

|     |     |     |
| --- | --- | --- |
| [DanielViberg/lsp](https://github.com/DanielViberg/lsp) | A lightweight, pure vim9script lsp client | ⭐2 |
| [yegappan/lsp](https://github.com/yegappan/lsp/tree/main) | Language Server Protocol (LSP) plugin for Vim9 | ⭐797 |
| [h-east/lsp.vim](https://github.com/h-east/lsp.vim) | A Language Server Protocol client for Vim, written in Vim9 script. | ⭐14 |
| [creativenull/vim-lspclient](https://github.com/creativenull/vim-lspclient) | A highly experimental lsp client for vim. Written in vim9script. | ⭐18 |
| [saccarosium/yegappan-lsp-settings](https://github.com/saccarosium/yegappan-lsp-settings) | Quickstart configs for yeggapan lsp client | ⭐4 |

## Libraries

|     |     |     |
| --- | --- | --- |
| [pit-ray/vim-autograd](https://github.com/pit-ray/vim-autograd/tree/vim9) | Automatic differentiation library written in pure Vim script. | ⭐29 |
| [lifepillar/vim-colortemplate](https://codeberg.org/lifepillar/vim-colortemplate/src/branch/v3) |  The Toolkit for Vim Color Scheme Designers! | ⭐9 |
| [lifepillar/vim-devel](https://codeberg.org/lifepillar/vim-devel) | The workbench for modern Vim development  | ⭐4 |

## Markdown

|     |     |     |
| --- | --- | --- |
| [DanBradbury/prettyview.vim](https://github.com/DanBradbury/prettyview.vim) | Render markdown inside Vim: :PrettyView toggles between source and a styled rendering (Vim9 script) | ⭐1 |
| [JosefAlbers/thumb](https://github.com/JosefAlbers/thumb) | Popup images and render LaTeX directly in Vim | ⭐0 |
| [ubaldot/vim-markdown-extras](https://github.com/ubaldot/vim-markdown-extras) | Modern note taking plugin with markdown focus | ⭐13 |
| [greeschenko/vimsidian](https://github.com/greeschenko/vimsidian) | Minimalistic Obsidian-like note system inside Vim (Vim9script). | ⭐2 |

## Miscellaneous

|     |     |     |
| --- | --- | --- |
| [nda-cunh/PropColor](https://github.com/nda-cunh/PropColor) | vim9script plugin to draw colors in your editor | ⭐4 |
| [nda-cunh/SupraIcons](https://github.com/nda-cunh/SupraIcons) | Icons and Palette plugin vim9 | ⭐2 |
| [jessepav/vim-boxdraw](https://github.com/jessepav/vim-boxdraw) | Vim 9 plugin to draw boxes, tables, and lines | ⭐9 |
| [ubaldot/vim-calendar](https://github.com/ubaldot/vim-calendar) | Calendar in Vim9 | ⭐2 |
| [mao-yining/vim-competitest](https://codeberg.org/mao-yining/vim-competitest) | CompetiTest.vim is a Vim plugin for Competitive Programming: it can manage and check testcases, download problems and contests from online judges and much more. | ⭐1 |
| [wolandark/vim-ez-emoji](https://github.com/wolandark/vim-ez-emoji) | An easy emoji plugin for vim written in vim9script | ⭐12 |
| [ubaldot/vim-helpme](https://github.com/ubaldot/vim-helpme) | Can't you remember stuff? Try this! | ⭐10 |
| [ubaldot/vim-outline](https://github.com/ubaldot/vim-outline) | A simple outline sketcher for different filetypes. | ⭐24 |
| [mags/vim-srt](https://codeberg.org/mags/vim-srt) | Vim9 subtitle filetype plugin | ⭐1 |
| [sevehub/vim9psgrep](https://github.com/sevehub/vim9psgrep) | vim9psgrep is a Vim9script plugin that integrates the power of ripgrep with Vim, utilizing PowerShell scripts and Visual Basic popups  | ⭐1 |

## Motion

|     |     |     |
| --- | --- | --- |
| [girishji/easyjump.vim](https://github.com/girishji/easyjump.vim) | The Vim motion you've always wanted. | ⭐19 |
| [girishji/fFtT.vim](https://github.com/girishji/fFtT.vim) | More accurate f, F, t, T navigation in Vim. | ⭐10 |
| [monkoose/vim9-stargate](https://github.com/monkoose/vim9-stargate) | modern alternative to easymotion written in vim9 | ⭐124 |

## Plugin Management

|     |     |     |
| --- | --- | --- |
| [DanBradbury/packview.vim](https://github.com/DanBradbury/packview.vim) | A Vim9 plugin manager for Vim with lockfile-based installs, lazy loading, and an interactive dashboard. | ⭐1 |
| [bennyyip/plugpac.vim](https://github.com/bennyyip/plugpac.vim) | Plugpac is a plugin manger written in Vim9 based on minpac, provides vim-plug-like experience | ⭐62 |

## Quickfix

|     |     |     |
| --- | --- | --- |
| [doruk/tsc-watcher-vim](https://codeberg.org/doruk/tsc-watcher-vim) | Quickfix list generation based on tsc output, uglier version of custom `set makeprg=...` for TS files | ⭐0 |
| [bfrg/vim-qf-diagnostics](https://github.com/bfrg/vim-qf-diagnostics) | Highlight quickfix errors, and display error messages as virtual text or in a popup window | ⭐29 |
| [bfrg/vim-qf-history](https://github.com/bfrg/vim-qf-history) | Navigate Vim's quickfix and location-list history using a popup menu | ⭐12 |
| [bfrg/vim-qf-preview](https://github.com/bfrg/vim-qf-preview) | Preview the quickfix item under the cursor in a popup window | ⭐55 |

## Statusline

|     |     |     |
| --- | --- | --- |
| [senioria/lines9](https://github.com/senioria/lines9) | A statusline/tabline plugin written in vim9script | ⭐2 |
| [Bakudankun/qline.vim](https://github.com/Bakudankun/qline.vim) | The quick, fully-customizable status line plugin written in cutting-edge Vim9 script. | ⭐43 |
| [vim-airline/vim-airline](https://github.com/vim-airline/vim-airline) | lean & mean status/tabline for vim that's light as air | ⭐17955 |
| [kennypete/vim-tene](https://github.com/kennypete/vim-tene) | Vim 9 - teRNARY STATUSLIne | ⭐17 |
| [ShayHill/vim9-limelight](https://github.com/ShayHill/vim9-limelight) | Shade unfocused windows. Give a bright statusline color for active windows *when splits are open*. | ⭐10 |

## UI

|     |     |     |
| --- | --- | --- |
| [noscript/elevator.vim](https://github.com/noscript/elevator.vim) | Scrollbar for VIM | ⭐12 |
| [nda-cunh/indent_rainbow_vim](https://github.com/nda-cunh/indent_rainbow_vim) | vim9 plugin for indent_rainbow from supravim | ⭐3 |
| [Bakudankun/minimap.vim](https://github.com/Bakudankun/minimap.vim) | minimap plugin written in pure Vim9 script. | ⭐6 |
| [Bakudankun/partycursor.vim](https://github.com/Bakudankun/partycursor.vim) | PARTY OR IDE | ⭐2 |
| [nda-cunh/smear_cursor-vim](https://github.com/nda-cunh/smear_cursor-vim) | Fire your cursor ! | ⭐0 |
| [Bakudankun/sqroller.vim](https://github.com/Bakudankun/sqroller.vim) | Scrollbar plugin for those who don't need foldcolumn. | ⭐0 |
| [noscript/taberian.vim](https://github.com/noscript/taberian.vim) | Clickable tabs per VIM window | ⭐19 |
| [mao-yining/undotree.vim](https://github.com/mao-yining/undotree.vim) | The undo history visualizer for VIM | ⭐5 |
| [utubo/vim-anypanel](https://github.com/utubo/vim-anypanel) | 📑This is a plugin that helps you customize the tab panel.  | ⭐5 |
| [ubaldot/vim-extended-view](https://github.com/ubaldot/vim-extended-view) | A window is too small for your long buffer? Then, try this!   | ⭐6 |
| [kennypete/vim-popped](https://github.com/kennypete/vim-popped) | A plugin for Vim providing commands that use Vim’s builtin popup window functionality. | ⭐10 |
| [mattn/vim-smear-cursor](https://github.com/mattn/vim-smear-cursor) | *No description provided.* | ⭐7 |
| [kennypete/vim9-winswap](https://github.com/kennypete/vim9-winswap) | A Vim9 script plugin enabling easy swapping and putting of windows | ⭐3 |

## Vim Internal

|     |     |     |
| --- | --- | --- |
| [vim/.../pack/.../cfilter](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/cfilter) | :h package-cfilter | __N/A__ |
| [vim/.../pack/.../comment](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/comment/) | :h package-comment | __N/A__ |
| [vim/.../pack/.../helpcurwin](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/helpcurwin) | :h package-helpcurwin | __N/A__ |
| [vim/.../pack/.../helptoc](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/helptoc) | :h package-helptoc | __N/A__ |
| [vim/.../pack/.../hlyank](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/hlyank/) | :h package-hlyank | __N/A__ |
| [vim/.../pack/.../osc52](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/osc52) | :h package-osc52 | __N/A__ |
| [vim/.../pack/.../termdebug](https://github.com/vim/vim/tree/master/runtime/pack/dist/opt/termdebug) | :h package-termdebug | __N/A__ |

## Vim9 Script

|     |     |     |
| --- | --- | --- |
| [ubaldot/vim9-conversion-aid](https://github.com/ubaldot/vim9-conversion-aid) | A little help for upgrading your scripts to vim9 language. | ⭐17 |
| [lacygoill/vim9asm](https://github.com/lacygoill/vim9asm) | *No description provided.* | ⭐23 |
| [h-east/vim9ls](https://github.com/h-east/vim9ls) | A language server for Vim script, run by Vim itself | ⭐20 |
| [neoclide/vimls-go](https://github.com/neoclide/vimls-go) | Vim script language server written in go | ⭐28 |
| [DanBradbury/vinter](https://github.com/DanBradbury/vinter) | vim9script linter | ⭐4 |

## Vimrc

|     |     |     |
| --- | --- | --- |
| [habamax/.vim](https://github.com/habamax/.vim) | Personal .vim | ⭐85 |
| [kennypete/.vimrc](https://github.com/kennypete/.vimrc) | My .vimrc | ⭐4 |
| [lacygoill/config](https://github.com/lacygoill/config/tree/main/.config/vim) | *No description provided.* | ⭐1 |
| [bennyyip/dot-vim](https://github.com/bennyyip/dot-vim) | *No description provided.* | ⭐9 |
| [mao-yining/dotfile_vim](https://codeberg.org/mao-yining/dotfile_vim) | *No description provided.* | ⭐1 |
| [64-bitman/vim-config](https://github.com/64-bitman/vim-config) | *No description provided.* | ⭐2 |
| [ShayHill/vimfiles](https://github.com/ShayHill/vimfiles) | my personal vimfiles for mostly Python dev on Windows | ⭐1 |
| [beamiter/vimrc](https://github.com/beamiter/vimrc/) | vimrc | ⭐4 |

## Writing

|     |     |     |
| --- | --- | --- |
| [Galvarcus/bartleby](https://github.com/Galvarcus/bartleby) | A structured writing environment for Vim9. | ⭐1 |
