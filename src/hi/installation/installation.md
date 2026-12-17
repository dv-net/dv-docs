# स्थापना

स्क्रिप्ट PostgreSQL, Redis, `dv-signer`, `dv-processing`, `dv-merchant` और `dv-updater` स्थापित करती है।

यदि सर्वर पर `dv-processing` पहले से स्थापित है, तो स्क्रिप्ट उसे दोबारा स्थापित नहीं करती, बल्कि अपग्रेड करती है: देखें [dv-signer में अपग्रेड](./upgrade.md)।

## एक सर्वर पर स्थापना

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer` मालिकों की कुंजियाँ रखता है और ट्रांज़ैक्शन साइन करता है। `dv-processing` वाले सर्वर पर यह केवल `127.0.0.1` पर सुनता है और बाहर से उपलब्ध नहीं होता।

स्थापना के दौरान स्क्रिप्ट **`dv-signer` मास्टर पासवर्ड** (कम से कम 12 अक्षर) बनाने के लिए कहती है। मालिकों की सभी कुंजियाँ इसी से एन्क्रिप्ट होती हैं।

::: danger मास्टर पासवर्ड कहीं संग्रहीत नहीं होता और पुनः प्राप्त नहीं किया जा सकता
इसे किसी सुरक्षित स्थान पर रखें। इसके बिना `dv-signer` और उसके बैकअप में मौजूद कुंजियाँ नहीं खोली जा सकतीं।
:::

यदि फ़ायरवॉल चालू है, तो पोर्ट 80 और 443 खोलें।

## अलग सर्वर पर dv-signer {#separate-signer}

कुंजियाँ एक अलग सर्वर पर रखी जा सकती हैं, जिससे केवल `dv-processing` जुड़ता है।

1. `dv-signer` वाले सर्वर पर नीचे दी गई कमांड चलाएँ। `DV_SIGNER_HOST` में वह पता दें जिससे `dv-processing` जुड़ेगा; डिफ़ॉल्ट रूप से सर्वर का पहला IP लिया जाता है।

   ```bash
   sudo DV_SIGNER_ONLY=1 DV_SIGNER_HOST=signer.example.com bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   स्क्रिप्ट `dv-signer` स्थापित करती है, मास्टर पासवर्ड पूछती है और दूसरे सर्वर के लिए एक बार उपयोग होने वाले कनेक्शन कोड (`dvs1-…`) के साथ कमांड प्रिंट करती है। कोड 2 घंटे तक मान्य रहता है।

2. `dv-processing` और `dv-merchant` वाले सर्वर पर प्रिंट की गई कमांड चलाएँ:

   ```bash
   sudo DV_SIGNER_JOIN=<कोड> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

कोड में `dv-signer` का पता, उसके प्रमाणपत्र का फ़िंगरप्रिंट और एक बार का गुप्त मान होता है। सर्वरों के बीच कोई कुंजी या प्रमाणपत्र कॉपी नहीं किया जाता।

फ़ायरवॉल में `dv-signer` का पोर्ट (डिफ़ॉल्ट 9443) **केवल `dv-processing` सर्वर के लिए** खोलें। पोर्ट `DV_SIGNER_PORT` से बदला जाता है।

यदि कोड की अवधि समाप्त हो गई है, तो `dv-signer` सर्वर पर नया कोड बनाएँ:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## dv-processing को dv-signer से मैन्युअल रूप से जोड़ना {#manual-join}

संस्करण 0.10 से `dv-processing` `dv-signer` के बिना शुरू नहीं होता। `dv-processing` और `dv-merchant` पैकेज पहले स्थापित किए जा सकते हैं, लेकिन `dv-processing` तभी काम करता है जब वह स्थापित और अनलॉक किए गए `dv-signer` से जुड़ जाए। `dv-merchant` वॉलेट जारी करने और निकासी के लिए `dv-processing` का उपयोग करता है, इसलिए वह भी इसके बाद ही काम करता है।

आमतौर पर स्क्रिप्ट `dv-processing` को स्वयं जोड़ती है। यदि स्क्रिप्ट इस संदेश के साथ समाप्त होती है, तो मैन्युअल रूप से जोड़ें:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

ऐसा तब होता है, उदाहरण के लिए, जब स्क्रिप्ट बिना टर्मिनल के चलती है और मास्टर पासवर्ड नहीं पूछ पाती, या जब कनेक्शन कोड की अवधि समाप्त हो जाती है।

1. `dv-signer` तैयार करें। नए सर्वर पर तिजोरी बनाएँ (मास्टर पासवर्ड पूछा जाएगा), मौजूदा सर्वर पर उसे अनलॉक करें:

   ```bash
   sudo dv-signer admin init      # नई तिजोरी
   sudo dv-signer admin unlock    # मौजूदा तिजोरी
   ```

2. `dv-signer` सर्वर पर कनेक्शन कोड बनाएँ। `--addr` में वह पता दें जिससे `dv-processing` जुड़ता है:

   ```bash
   # उसी सर्वर पर dv-signer
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # अलग सर्वर पर dv-signer
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   कमांड एक बार उपयोग होने वाला कोड `dvs1-…` प्रिंट करती है।

3. `dv-processing` को उसके सर्वर पर जोड़ें और उसे रीस्टार्ट करें:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <कोड>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join` कोड में दिए प्रमाणपत्र फ़िंगरप्रिंट से `dv-signer` की जाँच करता है, उसमें `dv-processing` को पंजीकृत करता है और `config.yaml` में `signer:` अनुभाग जोड़ता है। बाकी कॉन्फ़िगरेशन नहीं बदलता।

## स्थापना के बाद

ब्राउज़र में `http://<सर्वर IP>` या इस IP से जुड़ा डोमेन खोलें और सेटअप पूरा करें। डोमेन कैसे जोड़ें: [डोमेन लिंकिंग](./domain-linking.md)।

## रीस्टार्ट के बाद dv-signer अनलॉक करना

`dv-signer` या सर्वर के हर रीस्टार्ट के बाद कुंजी तिजोरी लॉक हो जाती है। लॉक रहने तक `dv-processing` ट्रांज़ैक्शन साइन नहीं कर सकता और निकासी प्रतीक्षा करती है। मास्टर पासवर्ड से अनलॉक करें:

```bash
sudo dv-signer admin unlock
```

तिजोरी की स्थिति:

```bash
sudo dv-signer admin status
```

## dv-signer के बैकअप

```bash
sudo dv-signer admin backup
```

बैकअप मास्टर पासवर्ड से एन्क्रिप्टेड होता है और `/var/lib/dv-signer/backup` में सहेजा जाता है। बैकअप को नियमित रूप से किसी अन्य सर्वर या स्टोरेज पर कॉपी करें।

## स्क्रिप्ट के पैरामीटर

पैरामीटर `bash -c` से पहले पर्यावरण चर के रूप में दिए जाते हैं:

| चर | अर्थ |
|---|---|
| `DV_SIGNER_ONLY=1` | केवल `dv-signer` स्थापित करें |
| `DV_SIGNER_HOST=<होस्ट>` | `dv-signer` सर्वर का DNS नाम या IP, `DV_SIGNER_ONLY` के साथ |
| `DV_SIGNER_PORT=<पोर्ट>` | `dv-signer` पोर्ट, डिफ़ॉल्ट 9443 |
| `DV_SIGNER_JOIN=<कोड>` | दूसरे सर्वर पर `dv-signer` से जुड़ें |
| `DV_UPGRADE=1` | पुष्टि पूछे बिना अपग्रेड करें |

बिना टर्मिनल के (उदाहरण के लिए, किसी ऑटोमेशन सिस्टम से) चलाने पर स्क्रिप्ट मास्टर पासवर्ड नहीं पूछ सकती। तब तिजोरी अप्रारंभित रहती है और स्क्रिप्ट मैन्युअल रूप से चलाने वाली कमांड प्रिंट करती है।
