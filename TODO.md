## Functionality

- Have all CommandResult objects implement the Stringify interface so that the results can be displayed in JSON.
- implement FlagSet in cli/ in order to be able to use Visit() to run commands.
- custom flagSet.printDefaults() by referencing `func (f *FlagSet) PrintDefaults()` in the standard library.

## Modelling

- Update models to include latest changes.