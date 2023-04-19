# Configs

This is a (hopefully growing) list of different configs submitted by other users, or thought of by me :)

---

This config will list full paths to the files relative to the current working directory. For files outside the cwd the full path is shown.
Thanks to [@hinell](https://github.com/hinell) ([#12](https://github.com/LukasPietzschmann/telescope-tabs/issues/12))
```lua
require("telescope-tabs").setup({
	entry_formatter = function(tab_id, buffer_ids, file_names, file_paths, is_current)
		local entry_string = table.concat(vim.tbl_map(function(v)
			return v:gsub(vim.fn.getcwd() .. "/", "./")
		end, file_paths), ', ')
		return string.format('%d: %s%s', tab_id, entry_string, is_current and ' <' or '')
	end
})
```
---