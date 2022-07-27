# Documentation Standards
While working on a large project, consistency is important, therefore the documentation guidelines laid out below will be used as the standard, and will be upheld in any code pushed to GitHub.

## Function docstrings
Each function will have a docstring, and it will follow this pattern:
```python
def scroll_the_earth(earth_sys, target, bg_stars):
    """
    Description: Scroll the screen until the earth is at the center.
    Parameters:
        earth_sys [EarthSystem()] -> A reference to the EarthSystem instance
        target [tuple] -> Coords of the target point
        bg_stars [list] -> A list that contains the bg stars information.
    Returns:
        [bool] -> Return true if the earth has reached the center of the screen
    """
```
### Key points
* Brief (1-2 lines) description of the purpose of the function
* An indented list of parameters following this format:
  * `parameter [type] -> purpose`
* An indented list of objects returned by the function, that follows a similar pattern
  * `[type] -> purpose`

## Class docstrings
The documentation underneath a class definition looks very similar to function documentation, and will mirror the following example:
```python
class FullMenu():
    def __init__(self):
        """
        Description: A class to represent a full screen type menu. This type of
                     menu is used for the nodes connected directly to the Earth,
                     such as OPS, ACQUISITIONS, and CYBER, among others.
        Parameters: None
        Returns: FullMenu()
        """
```
### Key points
* The docstring is after the __init__ method
* Brief, accurate description of the purpose of the class
* Any parameters used in the __init__ function
* A reiteration of what the class creates

## Inline comments
Also known as "# comments", these are very common and should not be used sparingly. 
```python
# Determine if the fullmenu should be rendered
# If we have selected a node that has a menu
if earth_sys.selected in ['ACQUISITIONS', 'CYBER', 'INTEL', 'OPS',
                          'PERSONNEL']:
    # And there isn't another tab already selected
    if full_menu.cur_tab == None:
        # Set the cur_tab
        full_menu.cur_tab = earth_sys.selected

        # Update hovering trackers
        earth_sys.hovered = None
    else:
        # If we don't have a selected node, we don't render the fullmenu
        full_menu.cur_tab = None
```
### Key points
* Each piece of logic is explained
  * While lots of good comments is great, if the functions/variable names make it abundantly clear what is happening, there is no need for a comment
* Each comment is on its own line, and is separated from the code above by a newline
  * **Exception:** Directly underneath an if/else/for line, there is no need to use a newline

## Other notes
* As per usual, use your best judgement while commenting
* Comments are not required as part of the header for each file, however it doesn't hurt, especially if the file does not include classes