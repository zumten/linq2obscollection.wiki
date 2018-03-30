Linq to ObservableCollection is based on LINQ and aims to reproduce the LINQ experience with Observable collections. The following extension methods are currently supported :

* [ObservableCollection Selector](ObservableCollection-Selector) (Select)
* [ObservableCollection Filtering](ObservableCollection-Filtering) (Where)
* [ObservableCollection Grouping](ObservableCollection-Grouping) (GroupBy)
* [ObservableCollection Sorting](ObservableCollection-Sorting) (OrderBy)
* [ObservableCollection Concatenation](ObservableCollection-Concatenation) (Concat)
* [ObservableCollection Casting](ObservableCollection-Casting) (Cast)


There are plans to support the following LINQ methods in the future:

* ObservableCollection Type Filtering (OfType)
* ObservableCollection Flattening (SelectMany)


There are also additional blocks to work with WPF-specific complexities :

* [PropertyChanged Dispatching](PropertyChanged-Dispatching)
* [ObservableCollection Dispatching](ObservableCollection-Dispatching) (Dispatch)
* [ObservableCollection SplitEvents](ObservableCollection-SplitEvents) (SplitEvents)