question 1
expo-image-picker ~57.0.22
expo-location ~57.0.24
@react-native-async-storage/async-storage 2.2.0

question 2
without the check it would save the empty list before the loading is finished, so the saved items can be replaced by [] and we lose them

question 3
result.canceled is true (and assets is null) so the photo doesnt change

question 4
the camera gives the app direct access to the device so the user has to accept. the gallery picker is opened by the system and the app only gets the photo the user picked, not the whole gallery

question 5
the first number is the latitude and the second is the longitude

question 6
an item without a location has no latitude (undefined) and the link only shows if item.latitude !== undefined

question 7
it shows an alert "Location access was refused." and nothing else happens. these lines handle it:
if (status !== 'granted') {
Alert.alert('Location access was refused.');
return;
}

final questions
1.
npx expo install picks the version that works with our expo sdk, npm install takes the latest one
2.
because the camera and the location are private, so the user decides if the app can use them
3.
save the items on the phone and use them without internet, and open the camera or the share sheet directly from the app
