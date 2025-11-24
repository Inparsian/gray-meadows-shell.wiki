### A word of warning

Before you write your own custom overview module, you should keep in mind that overview modules are still fairly primitive.

For instance, they don't have support for multi-threading or asynchronous operations. What this means for you is any work that your module does would have to be done on the main thread, meaning that any functionality such as making web requests will cause Gray Meadows Shell to hang until the module is done working, which is undesirable behavior. This may change in the future.

### Actions

Having a look at where the ``OverviewSearchItem`` definition is (``/src/widgets/overview/item.rs``), at the time of writing this, there are four possible actions that an ``OverviewSearchItem`` can perform:
```rust
pub enum OverviewSearchItemAction {
    /// This invokes a command in the background, but it completely
    /// detaches it from the main process.
    Launch(String),

    /// This invokes a command in the background.
    RunCommand(String),

    /// This copies text to the clipboard.
    Copy(String),

    /// This will make the item run a specified closure. If the above
    /// actions don't satisfy what you need the item to do, you can try
    /// using this one.
    Custom(fn())
}
```

### Writing our module
Firstly, create a .rs file inside of ``/src/widgets/overview/modules``. We'll name the file ``example.rs``, and our module definition ``OverviewExampleModule``:
```rust
use crate::widgets::overview::{item::{OverviewSearchItem, OverviewSearchItemAction}, modules::OverviewSearchModule};

pub struct OverviewExampleModule;

impl OverviewSearchModule for OverviewExampleModule {
    /// Here you would define all of the extensions that would invoke your module.
    /// It is recommended that you have multiple, both short-hand and long-hand
    /// extensions.
    fn extensions(&self) -> Vec<&str> {
        vec!["example", "exmple", "e"]
    }

    /// Here you would define the icon the search bar will switch to if this module
    /// is invoked. This uses the MUI icon standard, you can go here to find an icon:
    /// https://fonts.google.com/icons
    fn icon(&self) -> &str {
        "star"
    }

    /// Here you would define the actual query processing that occurs behind
    /// the scenes, and the search items that are returned.
    fn run(&self, query: &str) -> Vec<OverviewSearchItem> {
        vec![
            OverviewSearchItem {
                /// The item title.
                title: query.to_string(),

                /// An optional item subtitle to categorize results, describe what the
                /// item will do, etc.
                subtitle: Some("Copy this to clipboard".to_string()),

                /// The GTK4 icon at the beginning of this item.
                icon: "text-x-generic".to_string(),

                /// What the search item will do once it is activated.
                /// See above for possible actions.
                action: OverviewSearchItemAction::Copy(query.to_string()),

                /// The short text that pops up on the right when the item is focused.
                /// Keep it short and in lowercase.
                action_text: "copy".to_string(),

                /// To highlight your query using lazy matching indices. You typically
                /// shouldn't need to use this unless you're writing a search module
                /// where you want to see where occurrences of characters in your query
                /// are in the results.
                query: None
            }
        ]
    }
}
```

### Making our module work
Afterwards, head into ``/src/widgets/overview/mod.rs`` and append your module to the static ``MODULES`` variable, which is located near the top of the file:
```rust
static MODULES: Lazy<Vec<&(dyn OverviewSearchModule + Send + Sync)>> = Lazy::new(|| vec![
    // *snip*
    &modules::example::OverviewExampleModule
]);
```