Welcome to the Api wiki!


***
## XML Sample
```
<gkxml version="1.0" date="2016-05-09T21:42:27.719Z">
  <geokrety>
    <geokret id="57383">
      <name><![CDATA[Kocham Cypr]]></name>
      <description><![CDATA[Miejsce jedno z najbardziej ulubionych przez moją żonę i wspólniczkę w geocachingu.Załączony przedmiot to pamiątka z wyspy Afrodyty nazywany okiem cyklopa. Niech pokona conajmniej odległość z Warszawy do Larnaki i z powrotem.]]></description>
      <owner id="32841"><![CDATA[szpakul]]></owner>
      <datecreated/>
      <distancetravelled dist="0"/>
      <places>1</places>
      <state>0</state>
      <missing>0</missing>
      <position latitude="52.48167" longitude="20.90650"/>
      <waypoints>
        <waypoint id="918847"><![CDATA[OP8FWW]]></waypoint>
      </waypoints>
      <type id="0">Traditional</type>
      <image title="Oko Cyklopa">1462822923fe7zm.jpg</image>
      <moves last_id="918847">
        <move>
          <id>918847</id>
          <position latitude="52.48167" longitude="20.90650"/>
          <wpt alt="pl">OP8FWW</wpt>
          <date moved="2016-05-09 23:00"/>
          <user id="32841"><![CDATA[szpakul]]></user>
          <application using=""/>
          <comment/>
          <logtype id="0">Dropped to</logtype>
          <distancetravelled unit="km">0</distancetravelled>
        </move>
      </moves>
    </geokret>
  </geokrety>
</gkxml>
```






## Standard
| field | page parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| gkid               | X | X | X | X | X | X |
| name               | X | X | X | X |   |   |
| waypoint           | X | X | X | X | X | X |
| missing            | X |   | X |   |   |   |
| distancetravelled  | X | X | X | X |   |   |
| state              | X | X | X | X |   |   |
| image avatar uri   | X |   | X |   |   |   |
| last_pos_id        | ? | X |   |   |   |   |
| last_log_id        | X | X | X |   |   | X |


## Details
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| gkid               | X | X | X | X | X |   |
| description        | X |   | X |   |   |   |
| owner id           | X | X | X |   |   |   |
| owner name         | X |   | X |   |   |   |
| datecreated        |   |   | X |   |   |   |
| places             | X |   |   |   |   |   |
| position latitude  |   | X | X | X | X | X |
| position longitude |   | X | X | X | X | X |
| type id            | X | X | X |   |   |   |
| type name          | X |   | X |   |   |   |
| image title        | X |   |   |   |   |   |
| image uri          | X |   |   |   |   |   |
| image avatar title | X |   | X |   |   |   |
| votes              | X |   |   |   |   |   |

## Moves
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| ALL LOGS                | X |   |   |   |   |   |
| UPDATES LOGS            |   |   |   |   |   |   |
| id                      | X |   | X |   |   | X |
| position latitude       |   |   | X |   | X | X |
| position longitude      |   |   | X |   | X | X |
| wpt                     | X |   | X |   | X | X |
| date moved              | X |   | X |   | X | X |
| date logged             |   |   | X |   |   |   |
| user id                 | X |   | X |   |   |   |
| user name               | X |   | X |   |   |   |
| application using (api) | X |   |   |   |   |   |
| application name        | X |   |   |   |   |   |
| message                 | X |   | X |   |   | X |
| logtype id              | X |   | X |   |   | X |
| logtype name            | X |   | X |   |   |   |
| distancetravelled unit  | X |   |   |   |   |   |
| distancetravelled value | X |   |   |   |   | X |
| country                 | X |   |   |   | X | X |


## Moves comments
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| comment                 | X |   |   |   |   |   |
| type                    | X |   |   |   |   |   |








