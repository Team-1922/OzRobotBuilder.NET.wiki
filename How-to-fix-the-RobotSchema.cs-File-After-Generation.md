The XSD tool for generating C# classes from an XML Schema is great, however it does leave the code in not quite the best place.  Here is a list of things to do after generation to fix it:

* add namespace "Team1922.MVVM.Models"
* Remove "[System.Serializable]" attribute
* Add "#if NET461 #endif" around each "[System.ComponentModel.DesignerCategoryAttribute("code")]" attribute