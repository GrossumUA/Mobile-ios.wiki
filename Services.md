# LocationService

**This service will help you to start location tracking and will notify you if locations settings have been turned off**

Add description to NSLocationAlwaysUsageDescription or NSLocationWhenInUseUsageDescription in order to use location Service
Add this property to your class and init it with valid arguments, add delegate and enjoy.

`var locationSerice: LocationService = {
    let alertTitles = AlertTitles(title: "Location Service",
                                  message: "Location service is disabled! Please turn on it in Settings",
                                  actionButtonTitle: "Go to Settings",
                                  cancelButtonTitle: "Cancel")
    let locationPermissions = LocationPermissions(settingAlertTitles: alertTitles)
    let locationSerice = LocationService(withLocationUsage: .requestAlwaysAuthorization,
                                         locationPermissions: locationPermissions)
    return locationSerice
}()`

**P.S.: requires AlertActionBuilder and AlertBuilder**