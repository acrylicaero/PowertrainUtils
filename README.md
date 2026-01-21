# PowertrainUtils
A C# WinForms app that aids in the modification of Forza Horizons Powertrain swaps.
When importing a GameDB, the game db MUST be unencrypted, i plan to add future support for automatic unencryption for supported game versions.
the car section is the car that will get the custom engine, while the engine section is where you chose the car that has the engine you want, i will be adding propper names for cars and engines in future development.
there is also a detected section which shows all the detected Engine swaps that differ from the original swaps in game, you can also select one of these swaps and delete it if so desired, THIS IS NOT UNDOABLE, i may add support for recovery later on in development if needed.
you have to set a price on the swap before you write the data, you wont be able to add swaps without a price, if you dont want a price the lowest you can go is 1.
supported games are Forza Horizon 4 (STEAM 1.478.564) and Forza Horizon 5 (STEAM 1.634.818)
