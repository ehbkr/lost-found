question 1
expo-image-picker ~57.0.22
expo-location ~57.0.24
@react-native-async-storage/async-storage 2.2.0

question 2
without the check it would save the empty list before the loading is finished, so the saved items can be replaced by [] and we lose them

question 3
result.canceled is true (and assets is null) so the photo doesnt change
