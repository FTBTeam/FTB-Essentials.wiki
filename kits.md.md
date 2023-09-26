# Kits

## Overview

**Kits** are configured collections of items, along with an optional cooldown, which can be given to players. By default, all kit commands require admin permissions to use, so they are typically intended for use with solutions like Command Blocks, which run commands with admin permissions.

## Creating Kits

There are three similar ways of creating a new kit:

### From the contents of a block

Place the items you want in the kit (ensuring item counts are correct), then while looking at the block, type:

`/kit create_from_block_inv <kitname>`

### From your player inventory

Have all of the kit items anywhere in your inventory, and type:

`/kit create_from_player_inv <kitname>`

This will create a kit from all of the items in your inventory.

### From your hotbar

Have all of the kit items anywhere in your hotbar, and type:

`/kit create_from_player_hotbar <kitname>`

This will create a kit from just the items on your hotbar. This could be convenient if you're creating two or more kits, and want to be able to shuffle the right items around in your inventory.
