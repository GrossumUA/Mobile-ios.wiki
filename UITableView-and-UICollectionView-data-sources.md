###**DataSource**

In many projects we use UITableView, UICollectionView for displaying some lists of information and each time we are implementing UITableViewDataSource, UICollectionViewDataSource. 

We were looking for simple and fast solution for implementation of those protocols and after some time we came to solution below.
Here we have:
1. Required.
   1.1 AbstractDataSource.swift - abstract data source that describes required methods.
   1.2 ArrayDataSource.swift - default implementation of data source  that uses array.
   1.3 ConfigurableCell.swift - protocol that describes required methods of any cell.
   1.4 FRCDataSource.swift - default implementation of data source  that uses FRC.
   1.5 SectionModel.swift - class that can be used for describing data for table or collection view with array data source.
2. TableView - default implementation of FRC/Array data source for UITableView.
3. CollectionView - default implementation of FRC/Array data source for UICollectionView.
4. View+DataSource - protocols that describing required properties/methods for data sources implementation.

**Example of implementation**

 - View/ViewController class

        class SomeView: UIView, ArrayTableViewProtocol { 
        	arrayDataVM: ViewModelType? {} 
        }

 - ViewModel class

        class SomeViewModel: ArrayTableViewModelProtocol {
         	typealias CellType = SomeCell
         	var arrayDataSource: TableViewArrayDataSource?
         }

 - Cell class

    	class SomeCell: UITableViewCell, ConfigurableCell {
		//MARK: - Properties 
		//MARK: - Functions internal 
		func configure<T>(viewModel: T) { }
	}