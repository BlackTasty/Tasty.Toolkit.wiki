Viewmodels basically accept any kind of object as a bindable property, but you'll soon notice that a List<T> object can get you only so far. For this WPF offers "ObservableCollections" but they are limited in their notification capabilities. This is where the "VeryObservableCollections" come into play!
Not only do they offer a better notification system, but they also allow for observing changes inside the collection in tandem with the Observer system. ([described here](https://github.com/BlackTasty/Tasty.Toolkit/wiki/Observing-classes))

## Change notifications in collections
In our example we assume that we have a Person class with multiple properties. If we wish to make a list of Person objects bindable and get notifications on list changes, all we need to to in our viewmodel is this:
```csharp
public class PeopleViewModel : ViewModelBase
{
    private VeryObservableCollection<Person> mPeople = new VeryObservableCollection<Person>("People");

    public VeryObservableCollection<Person> People
    {
        get => mPeople;
        set
        {
            mPeople = value;
            InvokePropertyChanged();
        }
    }
}
```

In the constructor of the VeryObservableCollection we pass the name of the property. After that every item that gets added or removed fires the "PropertyChanged" event inside the collection.

## Enabling Observer system
If you need to watch changes inside a collection, all you need to do is changing the constructor call to VeryObservableCollection slightly and the class containing your collection needs to implement the "ObservableClass" or "IObservableClass" ([described here](https://github.com/BlackTasty/Tasty.Toolkit/wiki/Observing-classes)).
```csharp
public class Phonebook : ObservableClass
{
    private VeryObservableCollection<Person> mPeople = new VeryObservableCollection<Person>("People");

    public VeryObservableCollection<Person> People
    {
        get => mPeople;
        set
        {
            observerManager.ObserveProperty(value);
            mPeople = value;
            InvokePropertyChanged();
        }
    }

    public Phonebook()
    {
        // Registers the ObserverManager object of the collection as a child
        ObserverManager.RegisterChild(mPeople.ObserverManager);
    }

    ~Phonebook()
    {
        // This is for clean code and is called once this object is disposed of. Unregister the ObserverManager of the collection
        ObserverManager.RegisterChild(mPeople.ObserverManager);
    }
}
```

***

> Next up: [Collections & Newtonsoft.Json](https://github.com/BlackTasty/Tasty.Toolkit/wiki/ViewModel---Collections-&-Newtonsoft.Json)