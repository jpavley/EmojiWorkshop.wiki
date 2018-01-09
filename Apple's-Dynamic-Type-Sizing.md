I found this really hard. But given that I have older eyes. Resolving small text is getting more difficult for me (and million of iOS users). So keeping the text readable and responsive to accessibility settings is super important to me. The hard part is not the coding! The hard part is constraints and debugging constraints!

# Here's How to Support iOS 11 Dynamic Type for UITableViews

The setup: a UITableViewController, a UITableViewCell, a Main.Storyboard, a custom table cell xib 

## UITableViewController

In viewDidLoad() add the following lines after you load your custom xib

`       tableView.rowHeight = UITableViewAutomaticDimension`

`       tableView.estimatedRowHeight = 300 // use a large number, small estimates == bad layout`


## UITableViewCell

Nothing unusual here. You just need to have one

## Main.Storyboard

Nothing unusual here. You need a UITableView or UITableViewController. I do all my work with a UITableView embedded in a generic UIViewController because I like to control all the UX details.

## Custom Table Cell Xib

Here is where the Magic Happens! The hard part! Don't pull out all your hair. It will be easy if you follow in my foot steps and do not stray from the path. (Which might be impossible because we're talking custom xib work!)

Create a xib the usual way and make sure your UITableViewController or UIViewController can load it. Here is a reminder...

`       let cellNib = UINib(nibName: "MyNib", bundle: nil)`

`       myTable.register(cellNib, forCellReuseIdentifier: "MyNib")`

Now open up your xib storyboard and take a deep breath. Turn off the distractions. You need to concentrate!

Let's say you have 3 labels you want to be responsive to Dynamic Type. If the font is large the height of each label grows to accommodate the text. It wraps to multiple lines and independently grows the height of each cell to accommodate each of the labels. Very nice!

The goal is not to have fixed widths or heights but to pin all the labels to the cell walls such that iOS can layout the cell and resize it based on your constraints. It's really important to understand that to make Dynamic Type work you need 100% pinning: top, bottom, left, and right. And no conflicting constraints! Mining this little nugget of knowledge is what flummox me for a couple of hours until I slept on it and awoke inspired!

But there is more that just proper pinning and construction of constraints! There is much Xcode clicking!

1. Drag out arrange and size your three labels.
2. For each label set the following attributes:
   - **Font** to a Text Style like Headline, Caption 1, or Footnote. Don't hardcode to a font and size!
   - Check **Dynamic Type** (Automatically Adjust Fonts). Note to Apple: This is all you should have to do! In the
     next update to Xcode please empower this little checkbox to set all the settings for us. Semi-support of 
     Dynamic Type makes no sense!
   - Set the number of **Lines** to 0.
3. Now add your constraints. I recommend all pins! Think like an automated layout engine! Work from one corner, top-left, down to the opposite corner, bottom-right!
   - Pin the first label to the left, top, and right of the cell
   - Pin the second label to the left of the cell, to the cell above it, to the right of the cell.
   - Pin the third label as you did the second.
   - Also pin the third, and last, label to the bottom of the cell wall. (This is critical! You have created a logical circuit that the layout engine can follow without ambiguity.)

Now run your app, play with the accessibilities settings and either do a victory dance or start pouring over Stack Overflow looking for answers. (Just make sure you set every little detail correctly, made a logical circuit of constraints, and have no conflicts and you should be good.) 