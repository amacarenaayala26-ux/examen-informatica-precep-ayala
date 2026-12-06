# Planilla de asistencia

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):
- https://docs.google.com/spreadsheets/d/1TCwGn2UysY87yC-kO8FvA6IoiRHkynwZA1EmXnxOTVM/edit?usp=sharing
- **Archivo subido:** planilla.xlsx

## Hojas incluidas
1. Datos
2. Clasificación
3. Resumen del curso
4. Plan de contactos

## Fórmulas principales utilizadas
-=Datos!A2
=Datos!B2+Datos!C2
=(20-B2)/20
=IF(C2>=0.9,"Sin alerta",IF(C2>=0.8,"Seguimiento","Intervencion"))
=IF(Datos!D2>=5,"SI","")
=Datos!E2
=AVERAGE(clasificacion!C2:C29)
=COUNTIF(clasificacion!D2:D29,"sin alerta")
=COUNTIF(clasificacion!D2:D29,"seguimiento")
=COUNTIF(clasificacion!D2:D29,"Intervencion")
=SUM(Datos!B2:B29)
=SUM(Datos!C2:C29)
=COUNTIF(clasificacion!E2:E29,"SI")
=COUNTIFS(clasificacion!D2:D29,"SEGUIMIENTO",clasificacion!F2:F29,"NO")
=COUNTIFS(clasificacion!D2:D29,"INTERVENCION",clasificacion!F2:F29,"NO")
=IF(D2="","",IF(D2="INTERVENCION","1-ALTA","2-MEDIA"))
=IF(D2="","","PRECEPTOR/A")
=IF(D2="","",IF(D2="INTERVENCION",DATE(2026,12,9),DATE(2026,12,16)))
=IFERROR(B2/C2,0)
=SUMA(B2:B29)
=PROMEDIO(B2:B29)
=MAX(B2:B29)
=MIN(B2:B29)
=CONTAR.SI(B2:B29,">=5")
=SI(B2>=5,"SI","NO")
=SI.ERROR(B2/C2,0)
-

## Gráfico
Qué muestra:concepto	formula
asistencia promedio	87%
sin alerta	16
seguimiento	7
intervencion	5
asistencia justificadas	30
asistencia injustificadas	45
con alerta de puntualidad	4
seguimiento/intervencion/sin contacto	8
