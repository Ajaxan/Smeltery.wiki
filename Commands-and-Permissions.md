# Commands

commands:
   smeltery:
      description: Give yourself Smeltery Alloys!
      usage: /smeltery <RecipeTag>
      permission: smeltery.command
      permission-message: You don't have permission to use this

# Permissions

permissions: 
   smeltery.command: # Allows players to give themselves smeltery Alloys. Highly recommend keeping this OP only.
      default: op
   smeltery.smelt: # Allows players to add materials to a forge.
      default: true
   smeltery.cool: # Allows players to cool molten alloys in a cauldron.
      default: true
   smeltery.checktime: # Allows players to check the smelting time using a clock.
      default: true
   smeltery.remove: # Allows players to remove molten alloys from a forge.
      default: true