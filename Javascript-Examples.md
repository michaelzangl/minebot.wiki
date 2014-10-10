Here are some Javascript examples, to show you how some tasks can be done.

## TODO: List sheep colors
    var colors = {};
    var totalSheep = 0;
    minescript.getEntities(net.minecraft.entity.passive.EntitySheep.class, 50).forEach(function(sheep) {
      if (sheep.getColor() in colors)
        colors[sheep.getColor()]++;
      else
        colors[sheep.getColor()] = 1;
      totalSheep++;
    });
    for (color in colors) {
      minescript.displayChat(color + ": " + (100 * colors[color] / totalSheep) + "%");
    }