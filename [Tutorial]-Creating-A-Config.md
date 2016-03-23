NOTICE: This tutorial assumes that you have a mod that has a working Entry() and is loaded with a valid Manifest.

The first step in creating your own Config is to make a new class that inherits from the base Config class in the Modding API. This can be done like so:

    public class ExampleConfig : Config
    {
    
    }

Immediately following, you need to implement the generic override method as follows:

    public override T GenerateDefaultConfig<T>()
    {
        return this as T;
    }

From there, you are able to add any **properties** that you desire. Note that it is not advised to use fields, and that almost any variety and number of properties may be used. If Newtonsoft.JSON is compatible with it, it should work.
This can be accomplished in the following way:

    public class ExampleConfig : Config
    {
        public bool SomeBoolean { get; set; }

        public override T GenerateDefaultConfig<T>()
        {
            SomeBoolean = true;
            return this as T;
        }
    }

To clear up any confusions with how GenerateDefaultConfig works:
- GenerateDefaultConfig is called when initializing a config, creating an entirely new config, and when updating a config (the default config is created as a base, and then the user config is merged into it)
- GenerateDefaultConfig **should** contain a default setter for all of your properties.
- GenerateDefaultConfig **must** return "this as T" for the purpose of this tutorial. The "as T" is **very** important.

Now onto implementing said config; say the following is our mod class:

    public class ExampleMod : Mod
    {
        public override void Entry(params object[] objects)
        {
            Log.Info("ExampleMod by Zoryn => Initialized");
        }
    }
    
Assuming we want to be able to access the config from any point inside the class, we must make a property for it.
After defining it's property, we must also instantiate it. The API provides a very easy way to do this.

    public class ExampleMod : Mod
    {
        public static ExampleConfig ModConfig { get; private set; } //Note that 'static' is optional and depends on your needs

        public override void Entry(params object[] objects)
        {
            ModConfig = new ExampleConfig().InitializeConfig(BaseConfigPath);

            Log.Info("ExampleMod by Zoryn => Initialized");
        }
    }
    
Some obvious questions and answers here may be:

1. Why are we creating a new ExampleConfig()?
  + We must create a new instance of the config so that it's pointer isn't **null**

2. Why are we calling InitializeConfig() ?
  + This extension method uses internal calls in the API to load the JSON blob from your hard drive, merge its settings with a default-valued config, and then write any changes to the hard drive.

3. Where did "BaseConfigPath" come from?
  + "BaseConfigPath" is a built-in part of every mod that simply points to a config.json next to the mod's DLL.

4. Why are we setting ModConfig equal to the extension method?
  + The extension method returns a new instance of your config class that was created off of a JSON blob, so you must set your local config refernce equal to what the extension method generated.

From here, the only remaining methods that should be used in a modding environment are as follows:

1. ModConfig.ReloadConfig();
  + This will re-read the config off of the disk and return a **new instance** of your config class.

2. ModConfig.WriteConfig();
  + This will re-write the data within your config to the disk.

To call a property in your config, simply use something along the lines of "ModConfig.SomeBoolean" <= This will return the current bool value that is in the config.