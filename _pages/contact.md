---
layout: page
permalink: /contact/
title: Contact
nav: true
nav_order: 6
---

<br>
<br>

📧 Drop me a message here <a href="https://forms.gle/SZXkTCAEMRmNGSxX7"> (24/7 Response form)</a>. You can send your response whenever, yet don't forget "work-life-balance" 😊

<br>
<hr>

<div class="row justify-content-sm-center">
    <div class="col-sm-4 mt-3 mt-md-0">
        <p><b>Dr. Can T. Nguyen</b> <br>
        Faculty of Agriculture, Natural resources and Environment, Dong Thap University <br>
        783 Pham Huu Lau, Cao Lanh subdistrict <br>
        Dong Thap province 81121 <br>
        Vietnam </p>
        <span class="fa-solid fa-square-phone"></span> (84) 342 455 945 <br>
        <i class="fa-solid fa-envelope"></i> trongcan.ng@gmail.com
    </div>
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/DTHU.jpg" title="czp" class="img-fluid rounded z-depth-1" zoomable=true width="80%" %}
        <span class="copyright">&copy;</span> Dong Thap University <br>
    </div>
</div>

<br>
<br>

#### Directions to Dong Thap University

<div id="map" style="width:90%;height:500px"></div>

<script>
function myMap() {
  var myCenter = new google.maps.LatLng(10.420167,105.644532);
  var mapCanvas = document.getElementById("map");
  var mapOptions = {center: myCenter, zoom: 15};
  var map = new google.maps.Map(mapCanvas, mapOptions);
  var marker = new google.maps.Marker({position:myCenter});
  marker.setMap(map);

  var infowindow = new google.maps.InfoWindow({
  content: "Dong Thap University"
});

infowindow.open(map,marker);
}
</script>

<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyA7i6vSafRzNMdIaq-SslU9oycP9HMR9TM&callback=myMap">
</script>

<hr>
