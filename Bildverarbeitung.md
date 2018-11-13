### Alex Notizen
VGG-16 erkennt zwar gut alter und Geschlecht, für weitere Features ist es aber vielleicht sinnvoll erstmal einen Gesichts-ausschnitt zu erhalten (eventuell auch mit Augen Position um je nachdem nachher einfacher die Augenfarbe zu erhalten).
Hierfür bietet sich ein einfaches NN basierend auf "Haar-Cascades" an (also relativ einfache Kontrast Analyse zwischen verschiedenen Positionen im Bild) welches von Intel zur Verfügung gestellt wird und direkt mit OpenCV ausgeliefert wird (allerdings als separate XML Datei)

- https://github.com/shantnu/FaceDetect/blob/master/face_detect.py
- https://realpython.com/face-detection-in-python-using-a-webcam/