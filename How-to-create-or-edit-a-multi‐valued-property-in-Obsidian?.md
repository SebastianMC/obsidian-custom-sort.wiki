# Contents
1. How to create a multi-valued property in Obsidian using YAML property editor?
2. How to edit an existing multi-valued property in Obsidian using YAML property editor?
3. How to edit a multi-valued property in Obsidian using the source view mode?

# 1. How to create a multi-valued property in Obsidian? YAML property editor

![Obsidian create multi-line property](https://github.com/SebastianMC/obsidian-custom-sort/assets/23032356/ab333f5a-0953-40a2-aee8-9458c8dad4a8)

The key information is that **you use the `shift+enter` to insert a newline character** when editing the properties.
_* the `shift+enter` works on macOS. I need yet to confirm is the same works on Windows or if a different keys combination has to be used._

Highlights for the above movie:
- copy & paste of multi-line text unfortunately doesn't work in the Obsidian properties editor (video recorded on Obsidian 1.4.13)
- the multi-line text from clipboard is flattened after paste operation
- to (re)insert new lines use the `shift+enter` instead of the `enter` key alone (cursor keys work normally and allow you to navigate)
- hitting the `enter` key alone exists the property editor, which can be confusing

# 2. How to edit an existing multi-valued property in Obsidian? YAML property editor

![Obsidian edit multi-line property](https://github.com/SebastianMC/obsidian-custom-sort/assets/23032356/b1199f35-08be-432a-b69a-869b97f67a47)

The key information is that **you use the `shift+enter` to insert a newline character** when editing the properties.
_* the `shift+enter` works on macOS. I need yet to confirm is the same works on Windows or if a different keys combination has to be used._

Highlights for the above movie:
- multi-line property value is shown partially, when inactive. Upon activation (click and the cursor appears) the property editor gets expanded automatically showing more of the multi-line content
- hitting the `enter` key alone exists the property editor, which can be confusing

# 3. How to edit a multi-valued property in Obsidian using the source view mode?

Depending on your scenario, using the _source view mode_ could be the most convenient way of editing the multi-valued properties, like the `sorting-spec:`. It is closest to the old-fashioned plain text editing of YAML inline in Obsidian

![Obsidian edit multi-line property in source view mode](https://github.com/SebastianMC/obsidian-custom-sort/assets/23032356/f5220b56-d455-4c1f-852e-a1c4a0f1fa52)


