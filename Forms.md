### Localization
## Resx Localization
Localization is implemented using .resx resources based on the [official Xamarin sample](https://github.com/xamarin/xamarin-forms-samples/tree/master/UsingResxLocalization) as `LocalizationService` and `BaseLocalizationService`.

To support additional languages, create a .resx file language using the [CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=netframework-4.7.2) `TwoLetterISOLanguageName`. For example, `AppResources.ar.resx` for Arabic. Supported CultureInfos can be queried using [CultureInfo.GetCultures(types)](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.getcultures?view=netstandard-2.0) on each device.

The localized strings are then populated as XML data:
> 
    <data
        name="heavythunderstorm"
        xml:space="preserve">
        <value>Heavy thunderstorm</value>
        <comment>weather condition</comment>
    </data>

Localized strings can then be fetched using `LocalizationService.Translate(resourceName)`


## 

## Right to Left Text
RTL (Right-to-Left) language support is enabled using the [Xamarin Forms Device.FlowDirection Property](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.device.flowdirection?view=xamarin-forms)
> 
        public static Xamarin.Forms.FlowDirection FlowDirection { get; }

It can be set on the FlowDirection property of the ContentPage like so

>
        
    FlowDirection="{x:Static Device.FlowDirection}"