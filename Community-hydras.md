Here you are welcome to share your hydras!

## Windows management

<img width="600" src="https://user-images.githubusercontent.com/13056013/174650402-f8e64821-e946-459d-8e0c-b63176271c46.png">

For this hydra you need these plugins:
- [BufExplorer](https://github.com/jlanzarotta/bufexplorer)
- [WinShift.nvim](https://github.com/sindrets/winshift.nvim)

```lua
Hydra({
   hint = [[
 ^^^^^^     Move     ^^^^^^   ^^     Split         ^^^^    Size
 ^^^^^^--------------^^^^^^   ^^---------------    ^^^^------------- 
 ^ ^ _k_ ^ ^   ^ ^ _K_ ^ ^    _s_: horizontally    _+_ _-_: height
 _h_ ^ ^ _l_   _H_ ^ ^ _L_    _v_: vertically      _>_ _<_: width
 ^ ^ _j_ ^ ^   ^ ^ _J_ ^ ^    _q_: close           ^ _=_ ^: equalize
 focus^^^^^^   window^^^^^^
 ^ ^ ^ ^ ^ ^   ^ ^ ^ ^ ^ ^    _b_: choose buffer   ^ ^ ^ ^    _<Esc>_
]],
   config = {
      timeout = 4000,
      hint = {
         border = 'rounded'
      }
   },
   mode = 'n',
   body = '<C-w>',
   heads = {
      -- Move focus
      { 'h', '<C-w>h' },
      { 'j', '<C-w>j' },
      { 'k', '<C-w>k' },
      { 'l', '<C-w>l' },
      -- Move window
      { 'H', '<Cmd>WinShift left<CR>' },
      { 'J', '<Cmd>WinShift down<CR>' },
      { 'K', '<Cmd>WinShift up<CR>' },
      { 'L', '<Cmd>WinShift right<CR>' },
      -- Split
      { 's', '<C-w>s' },
      { 'v', '<C-w>v' },
      { 'q', '<Cmd>try | close | catch | endtry<CR>', { desc = 'close window' } },
      -- Size
      { '+', '<C-w>+' },
      { '-', '<C-w>-' },
      { '>', '2<C-w>>', { desc = 'increase width' } },
      { '<', '2<C-w><', { desc = 'decrease width' } },
      { '=', '<C-w>=', { desc = 'equalize'} },
      --
      { 'b', '<Cmd>BufExplorer<CR>', { exit = true, desc = 'choose buffer' } },
      { '<Esc>', nil,  { exit = true }}
   }
})
```

## Telescope

<img width="800" src="https://user-images.githubusercontent.com/13056013/175615004-8d1a80eb-8f18-4a1c-8d63-5db771f49614.png">

```lua
local telescope = require('telescope')
local function cmd(command)
   return table.concat({ '<cmd>', command, '<CR>' })
end

local hint = [[
 _f_: files       _m_: marks            _h_: vim help   _c_: execute command
 _o_: old files   _g_: live grep        _k_: keymap     _;_: commands history 
 _p_: projects    _/_: search in file   _r_: registers  _?_: search history
 ^
 ^ ^              ^ ^        _<Enter>_: Telescope       ^ ^            _<Esc>_
]]

Hydra({                                                                               
   hint = hint,                                                                       
   config = {                                                                         
      color = 'teal',                                                                 
      invoke_on_body = true,                                                          
      hint = {                                                                        
         position = 'middle',                                                         
         border = 'rounded',                                                          
      },                                                                              
   },                                                                                 
   mode = 'n',                                                                        
   body = '<Leader>f',                                                                
   heads = {
      { 'f', cmd 'Telescope find_files' },                                            
      { 'g', cmd 'Telescope live_grep' },                                             
      { 'h', cmd 'Telescope help_tags', { desc = 'Vim help' } },                      
      { 'o', cmd 'Telescope oldfiles', { desc = 'Recently opened files' } },          
      { 'm', cmd 'MarksListBuf', { desc = 'Marks' } },                                
      { 'k', cmd 'Telescope keymaps' },                                               
      { 'r', cmd 'Telescope registers' },                                             
      { 'p', cmd 'Telescope projects', { desc = 'Projects' } },                       
      { '/', cmd 'Telescope current_buffer_fuzzy_find', { desc = 'Search in file' } },
      { '?', cmd 'Telescope search_history',  { desc = 'Search history' } },          
      { ';', cmd 'Telescope command_history', { desc = 'Command-line history' } },    
      { 'c', cmd 'Telescope commands', { desc = 'Execute command' } },                                                   
      { '<Enter>', cmd 'Telescope', { exit = true, desc = 'List all pickers' } },     
      { '<Esc>', nil, { exit = true, nowait = true } },                               
   }                                                                                  
})
```

