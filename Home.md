Welcome to the RPA_PruebaLuisFelix wiki!

Here is a simple flow chart:

```mermaid
graph TD;
    Main.xaml-->SBS_ExtraerTipoCambio;
    Main.xaml-->Outlook_EnviarCorreo;
    SBS_ExtraerTipoCambio-->D;
    Outlook_EnviarCorreo-->D;
```