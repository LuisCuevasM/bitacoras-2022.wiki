En esta capacitación se vio los distintos niveles y tipos de autonomía que pueden tener los vehículos autónomos.

El desafío de esta capacitación fue implementar un sistema de autonomía paralela de nivel ósea el duckiebot aun necesita un usuario que lo maneje con un joystick, pero este no debe atropellar patitos

El desafío no se alcanzó a completar el desafío pues, para esto se necesitaba de trabajos anteriores que por distintos problemas aún estaban pendientes.

La idea del funcionamiento es la siguiente:

def procesar_img(self, msg):
		bridge = CvBridge()
		image = bridge.imgmsg_to_cv2(msg, "bgr8") 
		image_out = cv2.cvtColor(image, cv2.COLOR_RGB2HSV)
		lower_limit = np.array([60, 100, 100])
		upper_limit =np.array( [100, 255, 255])
		mask = cv2.inRange(image_out, lower_limit, upper_limit)

		img_out = cv2.bitwise_and(image, image, mask=mask)



		#def procesar_img(self, img):
		# Cambiar espacio de color

		# Filtrar rango util

		# Aplicar mascara
		kernel = np.ones((5,5), np.uint8)
		img_erode = cv2.erode(mask, kernel, iterations=1)
		img_dilate = cv2.dilate(img_erode, kernel, iterations=1)


		# Definir blobs
		distancia = Point()
		_,contours, hierarchy = cv2.findContours(img_dilate,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)
		for cnt in contours:
			AREA = cv2.contourArea(cnt)
			if AREA>300:
				x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image, (x,y), (x+w,y+h), (0,255,0), 2)
				z = (480/h)
				distancia.x = x
				distancia.y = y
				distancia.z = z
			else:
				None

Primero se crea aún nodo en ros que se suscriba a la cámara y que publique las imágenes capturas.

La imagen que le llega a este nodo es procesada por la siguiente función 

En donde se le aplican distintas funciones para que detecte el color amarillo, lo identifique como un pato, le aplique un recuadro y calcule la distancia que está del pato.

Lo que falta por implementar es un crear otro nodo (controller)que se suscriba a al nodo creado anteriormente que controlo el duckiebot con instrucciones del joystick y también se suscriban al nodo que detecta la posición del pato para intervenir los comandos de velocidad dependiendo de la información que observemos del entorno.