Data binding - or to be more precise the **MVVM** pattern (**M**odel-**V**iew-**V**iew**M**odel) - is an essential part in developing robust and scalable UI applications with WPF. To aleviate the setup of viewmodels and bindable collections this library offers some base classes from which you can extend.

In the following topics we're going to setup a basic viewmodel with properties inside.

# Getting started
Setting up a new viewmodel is pretty easy. All we have to do is extend a class with the "ViewModelBase" class:
```
public class MainViewModel : ViewModelBase
{
}
```

After this we create our bindable properties. For each property we want to bind we need both a class variable and a public property. Inside the *set* function of our property we call the method "InvokePropertyChanged()" from ViewModelBase. This in turn prompts WPF to update bindings to properties with the property name.
```
public class MainViewModel : ViewModelBase
{
    private string mName;
    private int mAge;
    private DateTime mBirthday;

    public string Name
    {
        get => mName;
        set
        {
            mName = value;
            InvokePropertyChanged();
        }
    }

    public int Age
    {
        get => mAge;
        set
        {
            mAge = value;
            InvokePropertyChanged();
        }
    }

    public DateTime Birthday
    {
        get => mBirthday;
        set
        {
            mBirthday = value;
            InvokePropertyChanged();
        }
    }
}
```

Please note that "InvokePropertyChanged()" can be called from anywhere inside the class, but you need to provide the name of the property you're trying to update. The reason why we can omit the name inside a property is because the method will fill in the name for us.
For example, if we want to update all of our properties with a method, we would do it like this:

```
public class MainViewModel : ViewModelBase
{
    public string Name { ... }

    public int Age { ... }

    public DateTime Birthday { ... }

    public void RefreshBindings()
    {
        InvokePropertyChanged("Name");
        InvokePropertyChanged("Age");
        InvokePropertyChanged("Birthday");
    }
}
```

## Change notifications in collections
Viewmodels accept all types of objects, but in order for the viewmodel to get notifications when a list changes, we need a VeryObservableCollecton<T>. This class extends the ObservableCollection<T> to improve on the notification system.
In our example we assume that we have a Person class with multiple properties. If we wish to make a list of Person objects bindable and get notifications on list changes, all we need to to in our viewmodel is this:
```
public class PeopleViewModel : ViewModelBase
{
    private VeryObservableCollection<Person> mPeople = new VeryObservableCollection<Person>("People");

    public VeryObservableCollection<Person> People
    {
        get => mPeople;
        set
        {
            mPeople= value;
            InvokePropertyChanged();
        }
    }
}
```

On initialization of the VeryObservableCollection we pass the name of the property. After that every item that gets added or removed fires the "PropertyChanged" event inside the collection.