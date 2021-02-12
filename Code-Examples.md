
1. Steganographieren eines Bildes
Das Bild liegt vor in Form einer URI Pfads. Für komplettes Beispiel: siehe Beispiel App [StegImageActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/StegImageActivity.java)
```
computeImage = (Button) findViewById(R.id.stegImageComputeStegButton);
computeImage.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    //das byte[] steganographyArray wird berechnet
                    steganographyArray =  computeSteganographyArrayFromByteArray(getUriMimType(rawFileUri), getBytesFromUri(rawFileUri), messageEditText.getText().toString().getBytes());
                    if(getUriMimType(rawFileUri).equals("png")) {
                        setImageViewFromByteArray(steganographyArray, encodedImageView);
                    }
                    if(getUriMimType(rawFileUri).equals("gif")) {
                        setImageViewFromByteArray(steganographyArray, encodedGifImageView);
                    }
                } catch (BitmapInaccuracyException e) {
                    e.printStackTrace();
                    Toast.makeText(getStegImageActivity(), "This image will not work due to Bitmap inaccuracies", Toast.LENGTH_LONG).show();
                }
            }
        });
```
```
private byte[] computeSteganographyArrayFromByteArray(String mimeType, byte[] inputData, byte[] message) throws BitmapInaccuracyException {
        try {
            if(mimeType.equals("png")) {
                Log.i("no stegano img size", String.valueOf(inputData.length));

                Steganography steganography = new ImageSteg();
                return steganography.encode(inputData, message);

            }

        } catch (MediaNotFoundException e) {
            e.printStackTrace();
        } catch (UnsupportedMediaTypeException e) {
            e.printStackTrace();
        } catch (MediaCapacityException e) {
            e.printStackTrace();
        } catch (MediaReassemblingException e) {
            e.printStackTrace();
        }
        return null;
    }
```
<br>
<br>

2. Dekodieren eines stegaongraphierten Bildes
Das Bild liegt in Form eines URI Pfads vor. Für Komplettes Beispiel: siehe Beispiel App [StegImageActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/StegImageActivity.java)

```
 decodeImageButton = (Button) findViewById(R.id.stegImageDecodeButtonId);
        decodeImageButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    //if the Data is of type PNG
                    if(getUriMimType(rawFileUri).equals("png") || getUriMimType(encodedFileUri).equals("png")) {
                        //ImageSte() responsible for PNG Steganography
                        Steganography imageSteg = new ImageSteg();
                        byte[] decodedResult = imageSteg.decode(steganographyArray);
                        decodedTextView.setText(new String(decodedResult));
                    }
                } catch (MediaNotFoundException e) {
                    e.printStackTrace();
                } catch (UnsupportedMediaTypeException e) {
                    e.printStackTrace();
                } catch (UnknownStegFormatException e) {
                    e.printStackTrace();
                }

            }
        }); 
```
<br>
<br>
3. Ein Bild soll steganographiert und hochgeladen werden auf Reddit
Das Bild liegt in Form eines URI Pfads vor. Für Komplettes Beispiel: siehe Beispiel App [UploadFileActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/UploadFileActivity.java)
```
uploadFileBtn = (Button) findViewById(R.id.uploadFileButtonId);
uploadFileBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {


                Runnable run = new Runnable() {
                    
                            SocialMedia socialMedia = null;
                            if(selectedNetworkString.equals("reddit")) {
                                socialMedia = new Reddit(null);
                            }
                            if(selectedNetworkString.equals("imgur")){
                                socialMedia = new Imgur(null);
                            }
                            socialMedia.setToken(new Token(accesToken, 999999999));

                            byte[] steganographedBytes = null;
                            if(getUriMimType(fullFileUri).equals("png")) {
                                Steganography imageSteg = new ImageSteg();
                                try {
                                    steganographedBytes = imageSteg.encode(steganographyArray, enterMessage.getText().toString().getBytes());
                                    Log.i("steganographedBytes size", String.valueOf(steganographedBytes.length));
                                    Log.i("UploadFile bytes", String.valueOf(steganographedBytes.length));
                                    boolean succesfullUpload =  socialMedia.postToSocialNetwork(steganographedBytes, MediaType.valueOf(getUriMimType(fullFileUri).toUpperCase()), enterSearchKeyword.getText().toString());

                                    
                                } catch (MediaNotFoundException e) {
                                    e.printStackTrace();
                                } catch (UnsupportedMediaTypeException e) {
                                    e.printStackTrace();
                                }
                                catch (MediaReassemblingException e) {
                                    e.printStackTrace();
                                } catch (MediaCapacityException e) {
                                    e.printStackTrace();
                                } catch (BitmapInaccuracyException e) {
                                    e.printStackTrace();
                                }
                            }
                        }
                    }
                };
                Thread t = new Thread(run);
                t.start();
 }
        });
``` 

<br>
<br>
3.1 Um ein gültiges AccesToken für Reddit zu bekommen kann die OAuthMainActivity verwendet werden. Diese wird mit den Parametern "selectedNetwork":"reddit" und die zu "activityToCall":"UploadFileActivity" aufgerufen.
```
Intent intent = new Intent(this, OAuthMainActivity.class);
        intent.putExtra("selectedNetwork","reddit);
        intent.putExtra("activityToCall", "UploadFileActivity");
        startActivity(intent);
```
Die UploadFileActivity bekommt nun das gültige AccesToken in dem Extra "accesToken". Das Netzwerk für welches dieses Token gilt wird via das Extra "selectedNetwork" in Kleinbuchstaben übergeben.
<br>
<br>

4. Auf ein SocialMedia Reddit soll ein Keyword "test" hinzugefügt werden. Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.subscribeToKeyword("test");
```

5. Auf ein SocialMedia Reddit soll ein Keyword "test" hinzugefügt werden, dieses soll ebenfalls persistiert werden. Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
String keyword = "test";
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.subscribeToKeyword(keyword);
JSONPersistentManager.getInstance().addKeywordForApi(APINames.REDDIT,keyword);
```<br>
<br>
6. Auf ein SocialMedia Reddit soll das keyword "test" entfernt werden und der JSONManager aktuellisiert werden.
Für Komplettes Beispiel: siehe Beispiel App [AddRemoveKeywordActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/AddRemoveKeywordActivity.java)
```
String keyword = "test";
SocialMedia socialMedia = new Reddit(new SocialMediaModel());
socialMedia.unsubscribeKeyword(keyword);
JSONPersistentManager.getInstance().removeKeywordForAPI(APINames.REDDIT,keyword);
```
<br>
<br>
7. Startet die suche auf Reddit für alle susbcribed Keywords im JSONPersistentManager für reddit, und gibt die Ergebnisse an ```implSocialMediaResults```. Für Komplettes Beispiel: siehe Beispiel App [ManageSocialMediasActivity](https://github.com/robertd99/StegaExampleApp/blob/main/app/src/main/java/com/example/stegaexampleapp/ManageSocialMediasActivity.java)
```
//sets a SocialMediaModel, if you have keywords and lastTimChecked save you can either
//set them via the SocialMediaModel itself or via the SocialMedia Controller

SocialMediaModel redditModel = new SocialMediaModel();
redditModel.putAllSubscribedKeywordsAndLastTimeChecked(JSONPersistentManager.getInstance().getKeywordAndLastTimeCheckedMapForAPI(APINames.REDDIT));
reddit = new Reddit(redditModel);

//adds implSocialMediaResults as Listener. implSocialMediaResults will get updated on
//the decoded Messages and when a lastTimeChecked for a specific keyword has changed
reddit.addAsListener(implSocialMediaResults);
reddit.startSearch();
```
