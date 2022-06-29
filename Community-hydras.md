Here you are welcome to share your hydras!

## Buffers and windows managment

![Screenshot from 2022-06-29 15-15-44(1)](https://user-images.githubusercontent.com/13056013/176436489-b8063f65-ea1b-4d00-85fd-37dc7ffb3c7c.png)

![Screenshot from 2022-06-29 15-25-25](https://user-images.githubusercontent.com/13056013/176436246-e30f4409-1c85-4e1e-aa2e-704c20b6a722.png)

For this hydras you need next plugins:

- [barbar.nvim ](https://github.com/romgrk/barbar.nvim)
- [BufExplorer](https://github.com/jlanzarotta/bufexplorer)
- [WinShift.nvim](https://github.com/sindrets/winshift.nvim)
- [smart-splits.nvim](https://github.com/mrjones2014/smart-splits.nvim)

```lua
local function cmd(command)
   return table.concat({ '<Cmd>', command, '<CR>' })
end

do
   local hydra_available, Hydra = pcall(require, "hydra")
   local barbar_available, _ = pcall(require, 'bufferline')
   local splits_available, splits = pcall(require, 'smart-splits')
   if not hydra_available or not barbar_available or not splits_available then
      return
   end

   local buffer_hydra = Hydra({
      name = 'Buffer',
      config = {
         timeout = 2000
      },
      heads = {
         { 'h', cmd 'BufferPrevious' },
         { 'l', cmd 'BufferNext', { desc = 'choose' } },

         -- Execute async functions synchronously to preserve animation.
         { 'H', function()
               vim.cmd 'BufferMovePrevious'
               vim.wait(200, function() vim.cmd 'redraw' end, 30, false)
            end },
         { 'L', function()
               vim.cmd 'BufferMoveNext'
               vim.wait(200, function() vim.cmd 'redraw' end, 30, false)
            end, { desc = 'move' } },
         { 'p',  cmd 'BufferPin', { desc = 'pin' } },
         { 'c', function()
               vim.cmd 'BufferClose'
               vim.wait(200, function() vim.cmd 'redraw' end, 30, false)
            end, { desc = 'close' } },

         { 'b',  cmd 'BufExplorer', { exit = true, desc = 'Explorer' } },
         { 'od', cmd 'BufferOrderByDirectory', { desc = 'by directory' } },
         { 'ol', cmd 'BufferOrderByLanguage',  { desc = 'by language' } },
         { '<Esc>', nil, { exit = true } }
      }
   })

   local function choose_buffer()
      if #vim.fn.getbufinfo({ buflisted = true }) > 1 then
         buffer_hydra:activate()
      end
   end

   keymap.set('n', 'gb', choose_buffer)

   Hydra({
      name = 'WINDOWS',
      hint = [[
 ^^^^^^     Move     ^^^^^^   ^^    Size   ^^   ^^     Split
 ^^^^^^--------------^^^^^^   ^^-----------^^   ^^---------------
 ^ ^ _k_ ^ ^   ^ ^ _K_ ^ ^    ^   _<C-k>_   ^   _s_: horizontally
 _h_ ^ ^ _l_   _H_ ^ ^ _L_    _<C-h>_ _<C-l>_   _v_: vertically
 ^ ^ _j_ ^ ^   ^ ^ _J_ ^ ^    ^   _<C-j>_   ^   _q_: close
 focus^^^^^^   window^^^^^^   ^ _=_ equalize^   _b_: choose buffer 
]],
      config = {
         timeout = 4000,
         hint = {
            border = 'rounded',
            position = 'middle'
         }
      },
      mode = 'n',
      body = '<C-w>',
      heads = {
         { 'h', '<C-w>h' },
         { 'j', '<C-w>j' },
         { 'k', [[<cmd>try | wincmd k | catch /^Vim\%((\a\+)\)\=:E11:/ | close | endtry<CR>]] },
         { 'l', '<C-w>l' },

         { 'H', '<Cmd>WinShift left<CR>' },
         { 'J', '<Cmd>WinShift down<CR>' },
         { 'K', '<Cmd>WinShift up<CR>' },
         { 'L', '<Cmd>WinShift right<CR>' },

         { '<C-h>', function() splits.resize_left(2)  end },
         { '<C-j>', function() splits.resize_down(2)  end },
         { '<C-k>', function() splits.resize_up(2)    end },
         { '<C-l>', function() splits.resize_right(2) end },
         { '=', '<C-w>=', { desc = 'equalize'} },

         { 's', '<C-w>s' },
         { 'v', '<C-w>v' },
         { 'b', choose_buffer, { exit = true, desc = 'choose buffer' } },
         { 'q', [[<Cmd>try | close | catch /^Vim\%((\a\+)\)\=:E444:/ | endtry<CR>]],
         { '<Esc>', nil,  { exit = true, desc = false }}
      }
   })
end
```