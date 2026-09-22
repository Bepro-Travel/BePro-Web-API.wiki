`POST backend/Utils/GetGooglePredictionDetails`

Resolves a `place_id` (from [`GetGooglePrediction`](GetGooglePrediction)) into a full place record, including city, country and coordinates.

This endpoint is rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

**Request body**

| Field | Type | Notes |
|---|---|---|
| `placeId` | string | The `place_id` from a `GetGooglePrediction` result. |

**Response**

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | see [Conventions](Conventions-and-Error-Handling) | |
| `googleResponse` | string | Raw Google Place Details response, as a JSON **string** (contains `address_components`, geometry/coordinates, etc). |

**Extracting what you need**: scan the parsed response's `address_components` for the entries typed `locality` / `postal_town` / `administrative_area_level_2` (city) and `country`, and read the coordinates from the geometry object. Map the result into the four fields `BeginHotelSearch` expects:

```json
{"placeId":"ChIJAVkDPzdOqEcRcDteW0YgIQQ"}
```

**Example response**
```json
{
   "googleResponse": {
      "html_attributions": [],
      "result": {
         "address_components": [
            {
               "long_name": "Berlin",
               "short_name": "Berlin",
               "types": [
                  "locality",
                  "political"
               ]
            },
            {
               "long_name": "Kreisfreie Stadt Berlin",
               "short_name": "Kreisfreie Stadt Berlin",
               "types": [
                  "administrative_area_level_3",
                  "political"
               ]
            },
            {
               "long_name": "Berlin",
               "short_name": "BE",
               "types": [
                  "administrative_area_level_1",
                  "political"
               ]
            },
            {
               "long_name": "Germany",
               "short_name": "DE",
               "types": [
                  "country",
                  "political"
               ]
            }
         ],
         "adr_address": "<span class=\"locality\">Berlin</span>, <span class=\"country-name\">Germany</span>",
         "formatted_address": "Berlin, Germany",
         "geometry": {
            "location": {
               "lat": 52.52000659999999,
               "lng": 13.404954
            },
            "viewport": {
               "northeast": {
                  "lat": 52.67545420869131,
                  "lng": 13.76111748460941
               },
               "southwest": {
                  "lat": 52.33823404386677,
                  "lng": 13.08834600183454
               }
            }
         },
         "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/geocode-71.png",
         "icon_background_color": "#7B9EB0",
         "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/generic_pinlet",
         "name": "Berlin",
         "photos": [
            {
               "height": 920,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/100990507489305992926\">Venula Tharusha</a>"
               ],
               "photo_reference": "AZLasHpcBLniWhO-9-OiAF5ppTo-izP-3YSrrQtFB_4Bvmgs3VjeZ-ZylpynikXAneXwo9sv9Tc_4svvIo0U2ktvIerodCRUIW2CjW8W8LJYwQq4ZZ8QNEdRJ9ivtde7wE1CjbRSL0Rhzn2EUf-qs3RH9tlZmvaFyofZWjmLfRPiAaI9tYjbXVa32wW3vrF1ViJx92Wo6m09VnUZA1jQatscT_uO-57aNMudlqYxTzGxiisgyj6GXeSaU7kgIEK2RGkgosWCChF373GQnGcpkms7_Wa9fWdGq5VSHtPch_O8HFuN4cH-u7NUNhw6EMKXiZhw-C3Y1A3dLOuJR2xUawcd8wdWOaThod-M26m9etT2kkqT4YCREfZaB2-pXXpHK9k4DqJPPAZ71d-lT1DOFEpAAuA85AdEoCdua8Ng22m4_LOo1PZi",
               "width": 736
            },
            {
               "height": 960,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/103045513905668335323\">ناصر مسعود</a>"
               ],
               "photo_reference": "AZLasHr3bcC_HdR-biyY0649pUd3hUxnB9USznjyqzDOiSJfPVZPtwTJC02DUp9GxUxUQ_32ShrUlYTrN2D1Igi-R8_B4HG3yFKabTONb556DNMqwQrAaI6lwgzh8KR7jIGae3zN770ErYiMVcyd9_sm2SA-uhYS6jalm2nl65mSq_Ns_ZD3cwznNpyjz6ULsg3UAWoVzW6fkVe1ZKQ-XXpcFre4jXnADNm4Kl8Vo3cqAG7hcqWaw7pigO61xJDf9EwEDkVX36d5B56P7fzGQNRxO93IkgV6vmXjU1RkNQ6eqNw-6GZCV-ofxyTt0fl5P_Yax3Kku7dJUogJsSGW5uy-kY6opBQTd3ZRE-5nMx4laSVMOaUHew9RDH2nEDqxAC4TAFyG088RmItMEKt6JatZCAyOrLF1gk9KcU8AEIynNfkF1A",
               "width": 871
            },
            {
               "height": 1299,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/113235678621954790854\">Dhananjay Baghel</a>"
               ],
               "photo_reference": "AZLasHodZxw3fI806naOPVnVDi0ASBLE18cvIPgCS2d37r1B-NKDudjvJzx_wwYxNy-8TnnahrlqzxWR-b5KZXbNna2a2L-dT1HDavO5BUBM_LbtVZEk1zHfwUNErw0KFpIyiZ4KkLzZn8sG1hpvUpw98AvXfHQk0l5lMa3bWPI-pdKgzbZx09spkzjsWjVqPPIjgQc3eBCEA2EZBSC58w6n8oexrsgpdwXNwrAMVqxvMscMO7slGS23qHYcrzmOlU6wn0WykdxVeW9Exp8LYtD6qfBQXDm3OONCZcjVcJepdIq8Sfdbx-FmirwuwjyTPP3mXLGfFv1cJJOU-PMO9VCtgO_CEqJBrGSA-pew3RAxdm0eMVum9ZVc4VA8M_qALsN8UMMaXizdy71ySjHtcA04FjtIt7HFpGNKaZsc3685SJRVUxU",
               "width": 1920
            },
            {
               "height": 4000,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/105514189016710438888\">Bruno Carregosa</a>"
               ],
               "photo_reference": "AZLasHqe-GyVmbX_DGqvasdB7SOJyH11u4kBwNXpp-VjX2OnnsdCJPqhSSxN-KsWdQ-CqT7z9ox2ZR3KElcOZfGsg_ED3ScSmIcVMBz48fR252PzIRFmqnuLqE3wqDvC3ijQx-ST4Kpu6PJcDuq1kfaJKiksg3mA49_0V02IzIv8MbyF5wLLW3bxuzYr_SMBNPLOGm09TkX8UMObvcHQ9llFTFVKgL7Dgz-becO4-QXMUz35_Pa6yAFJRrCQ4DQy7PmWkmztWTcY0aWMS2V6crx2-urmt3DI_sauCpPVkdKPZxGiSC9h7S4mSBhYl8cBQLdiTM1QMfItGHf6iLy4ibtmaSdswljBkW7AYqnAhGVxouVHXP5rO9J89URIpdoXs9hOVnyCIpbkWUmHIqNhzu1k34_JShSCcZQvSKSZkhh_8erq1PSS",
               "width": 3000
            },
            {
               "height": 1440,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/111086815439960428788\">Hardyal Singh Sahota</a>"
               ],
               "photo_reference": "AZLasHrOVjA_uZPIiXzX-k-q1q-_J1CsH16fxc7VFiKcH6CWNWRTb-Y0Qx7VkxYkAzGF4MD9vYko8P3bCvHaqZsAEJvDBFktieIt8_Xje8aYhudG79zzBfu373K_n7vu8s7REoDs6LqKRwYR545h-PfzmA9K2hHLRMmC5nbEbM9LwC4rURnhjk0GDGJEInxiT3pskQwzFlcBOJuxs39Fdnx537KrT4Ihq2KjgXlLKfFKXdNzDlnLLzYgU267SBLqQ7xiMQUbFo85C44RsCkyCfqaTL8clNhXQOsATVeW16Yskc8tMZrjIvUe7eH2ZrNmYz-uoYxoDIoYUyK_uKTbTfcJC-siXVX64J6wf57FXTr_1obj4xdX911xXA434QT9pyMtYTku1isNLNp4tOo-Gm1vm2FsYC5FNwjS7M-3wE3YQFl_Tg",
               "width": 1440
            },
            {
               "height": 2112,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/102938466735646365189\">Edward Liu</a>"
               ],
               "photo_reference": "AZLasHpQv2NiOpZrxAUadsMs-i-qXyyiUz-XUi2fxgK7YFlHHJxQFY7cduzQ7o6bPqtgT7ClWukkbdiZh0tpEmMMm81ZtKpX5QjXyZ18J-WZXNIJrH8xH0MoO8ZBMJ8k3KYK5A10YSonXaOplwut9s6a5jGNnZMv14expeXysXIEVWJzBMRHx7Us78EGmJ6fK1vyIVTA3RGsxhbLEzbtogvxiJvlQS_RFccM5LRS7mHmePGEz3oOnT_lGy_2JjEtmW-3aLwhGSZcezhTCF1s5GXShfDV0AfHneNihVGofB3YQmXx0UpS7xBbBWV2BSxDGbX4-IPJi-OwqwjpPobrjxTuMzYbYG8F67dDMX2oUXPQ_nbxmRRGhjihyH7YOf7FQOlJzdAgCuRDFz2HV7yRkstGEkFe0OEHX7UZiPAlv23uYt5fYsbk",
               "width": 2816
            },
            {
               "height": 4032,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/106038124948914858215\">w m</a>"
               ],
               "photo_reference": "AZLasHrDvlUQxL4ShSu3eAH5fhOWNZjpHSvyAWzlDP3zAAFdAW9Bfew6oL_ta4LorJ7asn8hcrfcG3r-YXSUhfwohANXix_AZpA2W_AY7UY3g1fD72hs92zL3XL4jrle9jLL5Kw2KSh5cfkFXlTYnJfbqKBEO8rvcsfM_94F6XwiCp7O1gpp9aPaAxp7bo18gwekV0FtLdnN9E-MOk_6hhfL37HPvDdt0uIM-phLxv60sTAOFKJlUAwsNd2IJqyZv8hoRsDslb6UhK_bLhY0hbbHV5KBfamwzBGJ-8lkl17f98mKM0T2quWNsGNGzE5QuVG5uXSQ658HCS3E_sYjTbTbUeHo4wxbF6X-BrnobbyZHUBt0I_pR5rUlr5lr0URFUXmPXDet-he5dejxE4H6tmgG-YxKmPjNxWNK3qwiuZ3a9KaZq4",
               "width": 3024
            },
            {
               "height": 683,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/113982387495517318170\">Ramon Gonzalez Llamazares</a>"
               ],
               "photo_reference": "AZLasHrESHbrAl-lUZFmNCZPHzO8JHduNx-AEoe1OjBkoKvLMpiLX9LFoTCmEnfQc16XYpK7b8QMSwqdDaIjKV36_Nte9LBVKV59GEeKTfj5hf_xZytzHgbL5LpaihCiv_ct6ptuoqDD4hbpw3vhOzQWbgxmyVOGvQGmZY8BmNqilNn2FKLZG9CkIu8FXfST1jKUjpPpDctBz9X7eHMHGUJwCLddqqlH2-6ULVT6mKnQ3KxNF6FCyzw8SYuxlpyLtP6hgK9fNgU9BSuUN4RcHEo5i7g62_XmcRlmbkcJbfhv0R18VhXMWq325zNp-zrHgIID7LfI6NybTftqKQyxHXwaviktr0yO227E8G-7aK7rFZarP6E_QNdjYpf5LNtSsNfLoHRnCalXDk4G_CF6G7MsHdedpBqpfvKaEY5Qos4XrKFUNw",
               "width": 1024
            },
            {
               "height": 4800,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/111587584731875359509\">Michael Maack</a>"
               ],
               "photo_reference": "AZLasHrD1F1vVHlmEOH_47YvuZ2AfSt_wWl2MVAfbe2XKlMPi5pGglvXqWcoYBW2Zy-Hn6qeIQS0YrYa0TOP2kWi8BxpPS7GSh_eAicqH7244KKqUptiEnXxdCXymz7x7_E7fm-QGtkUrAAkaRDWL2KrUAQeu4g5F6np8I7H9lqxhVo9dw21l5joslSvi1uKFrvDqK67WGKH3cgJfAFr1GPqQmCJOYexKUQxqtr7NuDupSvI7AQRv77fVngBkX47aFDoxu19MiKG5VpYNFa8gVIwTRkbppnohbNHBrjw-mzzS6sR6L50OmPZ5-Xvy8lcQVQVV8pSVB7G1kVTT3EpFus8wwspzrsUhqtBJqWnuIhF4ePAvZd75DX0u96mPVc6EciFpTTO2VJ4eQRdbeAOvs44FUHDpT244C_4AD-eoxFm472ECNG5",
               "width": 2701
            },
            {
               "height": 1536,
               "html_attributions": [
                  "<a href=\"https://maps.google.com/maps/contrib/110813646668309045933\">Baldassare Augueci</a>"
               ],
               "photo_reference": "AZLasHqmPOHk-MG3kn4bF4nEvz-s5riv3SnRVJBy2ukiNSVejsWdMb5cheQZ1JhdxTQ0jDslKGGKATx7nc9ejOs2N7CFK8zwJTBEv8vAewtGEXDo8Im-ujhtTR4qqwIUzkwHfoVcAeu6Pw2fn1lsozV3XhI_A6012gLqBORBxER1W1D25VMEq_Ua75INvCv-9awR9d3RGZ1RVCtlEdTYPG5IC7MYQVu03B7R2c_8VAhhI4LHP9f5yJONYzCkPwiBQ-joJmVErX81ZFDW3NvOHuk_njVkCJwrDZv-eve04efjlqFh8MDbarOdETDSFKURSXqH4bjvPch2g-oV37ND7new1sRltQFgZiv-inEmkrqANozssQeZKBdM1aO19GyqaM_tW60tAHYWXHv4H1FyTIcJQZrSqzUleTSuzhEM8TFU14T4BQ",
               "width": 2048
            }
         ],
         "place_id": "ChIJAVkDPzdOqEcRcDteW0YgIQQ",
         "reference": "ChIJAVkDPzdOqEcRcDteW0YgIQQ",
         "types": [
            "locality",
            "political"
         ],
         "url": "https://maps.google.com/?cid=297554536935865200",
         "utc_offset": 60,
         "vicinity": "Berlin"
      },
      "status": "OK"
   },
   "hasErrors": false,
   "errorMessage": null
}
```

**Screenshot Example**

<img alt="image" src="https://github.com/user-attachments/assets/c640108c-9333-4b93-b7d9-60585db84cff" />

***

Continue with [`BeginHotelSearch`](BeginHotelSearch) using these four values.
