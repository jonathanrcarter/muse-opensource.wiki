muse-platform
=============
The data format that has to be returned for the search screen to work is a json array in the format

<pre>

{
items = [
        {
            description = "";
            enclosure = "http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fdata.rbge.org.uk%2Fimages%2F501745%2F-1&size=LARGE&type=IMAGE";
            guid = "http://www.europeana.eu/portal/record/11616/E01A01251B8D468E5F3E6F26B0BAA52E0FF2B465.html?utm_source=api&utm_medium=api&utm_campaign=ZHKKYAIMYT";
            id = "/11616/E01A01251B8D468E5F3E6F26B0BAA52E0FF2B465";
            image = "http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fdata.rbge.org.uk%2Fimages%2F501745%2F-1&size=LARGE&type=IMAGE";
            rights = (
                "http://creativecommons.org/licenses/by-sa/3.0/"
            );
            title = "Calocedrus decurrens (Torr.) Florin";
            type = IMAGE;
            url = "http://europeana.eu/api//v2/record/11616/E01A01251B8D468E5F3E6F26B0BAA52E0FF2B465.json?wskey=ZHKKYAIMYT";
        },
        ......
        { }
    ];
    perpage = 100;
    "status_msg" = "";
    totalResults = 7;
    types =     [
        "#LANGUAGE",
        "&qf=LANGUAGE:en|en (7)",
        "#PROVIDER",
        "&qf=PROVIDER:OpenUp%21|OpenUp! (7)",
        "#COUNTRY",
        "&qf=COUNTRY:\"united+kingdom\"|united kingdom (7)"
    ];
    url = "http://europeana.eu/api/v2/search.json?query=Calocedrus&rows=100&start=1&wskey=ZHKKYAIMYT&profile=portal&qf=TYPE:IMAGE&qf=DATA_PROVIDER:\"Cat%C3%A1logo+Colectivo+de+la+Red+de+Bibliotecas+de+los+Archivos+Estatales\"&qf=DATA_PROVIDER:\"Biblioteca+Virtual+del+Patrimonio+Bibliogr%C3%A1fico\"&qf=DATA_PROVIDER:\"Biblioteca+Virtual+del+Ministerio+de+Defensa\"&qf=DATA_PROVIDER:\"Rijksmuseum\"&qf=DATA_PROVIDER:\"\U0418\U043d\U0441\U0442\U0438\U0442\U0443\U0442+\U0437\U0430+\U0431\U0430\U043b\U043a\U0430\U043d\U0438\U0441\U0442\U0438\U043a\U0430+\U0441+\U0426\U0435\U043d\U0442\U044a\U0440+\U043f\U043e+\U0442\U0440\U0430\U043a\U043e\U043b\U043e\U0433\U0438\U044f\"&qf=DATA_PROVIDER:\"Central+Library+of+Bulgarian+Academy+of+Sciences\"&qf=DATA_PROVIDER:\"Museu+Nacional+de+Arqueologia\"&qf=DATA_PROVIDER:\"The+Royal+Botanic+Garden+Edinburgh\"&qf=DATA_PROVIDER:\"University+of+Tartu,+Natural+History+Museum\"&qf=DATA_PROVIDER:\"Museum+of+Geology,+University+of+Tartu\"&qf=DATA_PROVIDER:\"The+National+Library+of+Poland+-+Biblioteka+Narodowa\"&qf=DATA_PROVIDER:\"Biblioteca+Valenciana+Digital\"&qf=DATA_PROVIDER:\"Fondo+Fotogr\U00e1fico+de+la+Universidad+de+Navarra\"";
}



</pre>


<pre>
{
    description = "";
    enclosure = "http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fdata.rbge.org.uk%2Fimages%2F502555%2F-1&size=LARGE&type=IMAGE";
    guid = "http://www.europeana.eu/portal/record/11616/06C84C18C79532DE75936F3FBD401BCCB54BD79F.html?utm_source=api&utm_medium=api&utm_campaign=ZHKKYAIMYT";
    id = "/11616/06C84C18C79532DE75936F3FBD401BCCB54BD79F";
    image = "http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fdata.rbge.org.uk%2Fimages%2F502555%2F-1&size=LARGE&type=IMAGE";
    rights =     (
        "http://creativecommons.org/licenses/by-sa/3.0/"
    );
    title = "Calocedrus decurrens (Torr.) Florin";
    type = IMAGE;
    url = "http://europeana.eu/api//v2/record/11616/06C84C18C79532DE75936F3FBD401BCCB54BD79F.json?wskey=ZHKKYAIMYT";
}

</pre>

<pre>

{
    data =     (
                {
            button2 = "images/wikipedia.png";
            "button2_link" = "http://en.wikipedia.org/wiki/Special:Search?search=schilder%3A+Vermeer%2C+Johannes&go=Go";
            button3 = "/images/wikimedia.png";
            "button3_link" = "http://commons.wikimedia.org/wiki/Special:Search?search=schilder%3A+Vermeer%2C+Johannes&go=Go";
            ccgooglesearch = "http://www.google.com/search?q=schilder%3A+Vermeer%2C+Johannes";
            ccsearchterm = "schilder: Vermeer, Johannes";
            ccwikipedia = "http://en.wikipedia.org/wiki/schilder:_Vermeer,_Johannes";
            ccwikipediasearch = "http://en.wikipedia.org/wiki/Special:Search?search=schilder%3A+Vermeer%2C+Johannes&go=Go";
            description = "Een dienstmaagd staat achter een tafel en schenkt melk uit een kruik in een aardewerken kom. Op de tafel staat een mand met brood en een stenen kruik, links een venster met een rieten mand en een koperen pot. Onderaan de muur rechts een rijtje tegels en een stoofje.";
            "facebook_appid" = 185778248173748;
            id = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
            identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
            img = "http://www.rijksmuseum.nl/media/assets/SK-A-2344";
            title = "Het melkmeisje ()";
            "twitter_image" = "http://www.europeana.eu/portal/sp/img/europeana-logo-en.png";
            "twitter_link" = "http://www.europeana.eu/portal/record/90402/18B27E0B0BE485841E31A57093650D3431F36444.html";
            "twitter_text" = "Het melkmeisje ()";
            type = IMAGE;
        }
    );
    data1 =     {
        buts =         (
        );
        links =         (
                        {
                comment = "Het melkmeisje (melkmeid)";
                id = 193;
                identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                ts = "2013-05-03 06:50:57";
                type = what;
                uid = "";
                url = "http://nl.wikipedia.org/wiki/Het_melkmeisje";
            },
                        {
                comment = "Het melkmeisje - Wikipedia";
                id = 197;
                identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                ts = "2013-05-03 10:30:23";
                type = what;
                uid = "";
                url = "http://nl.wikipedia.org/wiki/Het_melkmeisje";
            },
                        {
                comment = "Het melkmeisje - Wikipedia";
                id = 259;
                identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                ts = "2013-05-16 09:05:40";
                type = what;
                uid = "";
                url = "http://nl.wikipedia.org/wiki/Het_melkmeisje";
            },
                        {
                comment = "Dutch Golden Age - Wikipedia";
                id = 276;
                identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                ts = "2013-05-28 11:49:58";
                type = what;
                uid = "";
                url = "http://en.wikipedia.org/wiki/Dutch_Golden_Age";
            },
                        {
                comment = "Johannes Vermeer - Wikipedia";
                id = 198;
                identifier = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                ts = "2013-05-06 08:13:23";
                type = who;
                uid = "";
                url = "http://nl.wikipedia.org/wiki/Johannes_Vermeer";
            },
                        {
                comment = Rijksmuseum;
                id = "";
                identifier = "<null>";
                ts = "";
                type = "general link";
                uid = "";
                url = "http://www.rijksmuseum.nl/collectie/SK-A-2344";
            },
                        {
                comment = "View in Europeana";
                id = "";
                identifier = "<null>";
                ts = "";
                type = "general link";
                uid = "";
                url = "http://www.europeana.eu/portal/record/90402/18B27E0B0BE485841E31A57093650D3431F36444.html";
            },
                        {
                comment = "3 quarter of the 17th century";
                id = "";
                identifier = "<null>";
                ts = "";
                type = when;
                uid = "";
                url = "http://semium.org/time/16xx_3_quarter";
            },
                        {
                comment = 1660;
                id = "";
                identifier = "<null>";
                ts = "";
                type = when;
                uid = "";
                url = "http://semium.org/time/1660";
            }
        );
        meta =         (
                        {
                label = Creator;
                value = "con:schilder: Vermeer, Johannes";
            },
                        {
                label = Created;
                value = "ca. 1660 - ca. 1660";
            },
                        {
                label = Type;
                value = schilderij;
            },
                        {
                label = Rights;
                value = "\U00a7s P|http://creativecommons.org/publicdomain/mark/1.0/";
            },
                        {
                label = Contributor;
                value = "Aankoop met steun van de Vereniging Rembrandt";
            },
                        {
                label = Medium;
                value = olieverf;
            }
        );
        };
    };
    status = 0;
    "status_msg" = searched;
}


</pre>

The above item is based on the europeana original as follows :
<pre>

        original =         {
            action = "record.json";
            apikey = ZHKKYAIMYT;
            object =             {
                about = "/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                aggregations =                 (
                                        {
                        about = "/aggregation/provider/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                        edmDataProvider =                         {
                            def =                             (
                                Rijksmuseum
                            );
                        };
                        edmIsShownAt = "http://europeana.eu/api//73503423/redirect?shownAt=http%3A%2F%2Fwww.rijksmuseum.nl%2Fcollectie%2FSK-A-2344%3Fbt%3Deuropeanaapi&provider=Rijksmuseum&id=http://www.europeana.eu/resolve/record/90402/18B27E0B0BE485841E31A57093650D3431F36444&profile=full";
                        edmObject = "http://www.rijksmuseum.nl/media/assets/SK-A-2344";
                        edmProvider =                         {
                            def =                             (
                                Rijksmuseum
                            );
                        };
                        edmRights =                         {
                            def =                             (
                                "http://creativecommons.org/publicdomain/mark/1.0/"
                            );
                        };
                        webResources =                         (
                                                        {
                                about = "http://www.rijksmuseum.nl/collectie/SK-A-2344";
                            },
                                                        {
                                about = "http://www.rijksmuseum.nl/media/assets/SK-A-2344";
                            }
                        );
                    }
                );
                europeanaAggregation =                 {
                    about = "/aggregation/europeana/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                    edmCountry =                     {
                        def =                         (
                            netherlands
                        );
                    };
                    edmLandingPage = "http://www.europeana.eu/portal/record/90402/18B27E0B0BE485841E31A57093650D3431F36444.html";
                    edmLanguage =                     {
                        def =                         (
                            nl
                        );
                    };
                    edmPreview = "http://europeanastatic.eu/api/image?uri=http://www.rijksmuseum.nl/media/assets/SK-A-2344&size=LARGE&type=TEXT";
                };
                europeanaCollectionName =                 (
                    "90402_M_NL_Rijksmuseum"
                );
                europeanaCompleteness = 10;
                providedCHOs =                 (
                                        {
                        about = "/item/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                    }
                );
                proxies =                 (
                                        {
                        about = "/proxy/provider/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                        dcContributor =                         {
                            def =                             (
                                "Aankoop met steun van de Vereniging Rembrandt"
                            );
                        };
                        dcCreator =                         {
                            def =                             (
                                "schilder: Vermeer, Johannes"
                            );
                        };
                        dcDate =                         {
                            def =                             (
                                "derde kwart 17e eeuw"
                            );
                        };
                        dcDescription =                         {
                            def =                             (
                                "Een dienstmaagd staat achter een tafel en schenkt melk uit een kruik in een aardewerken kom. Op de tafel staat een mand met brood en een stenen kruik, links een venster met een rieten mand en een koperen pot. Onderaan de muur rechts een rijtje tegels en een stoofje."
                            );
                        };
                        dcFormat =                         {
                            def =                             (
                                "image/jpeg"
                            );
                        };
                        dcIdentifier =                         {
                            def =                             (
                                "SK-A-2344",
                                "RM0001.COLLECT.6417"
                            );
                        };
                        dcLanguage =                         {
                            def =                             (
                                nl
                            );
                        };
                        dcPublisher =                         {
                            def =                             (
                                "Rijksmuseum, Amsterdam"
                            );
                        };
                        dcSubject =                         {
                            def =                             (
                                "Iconclass code: 41C222",
                                "Iconclass code: 47I22311",
                                "Iconclass code: 41C6413",
                                "Iconclass code: 41C621",
                                "Iconclass code: 41B23",
                                "Iconclass code: 41A773"
                            );
                        };
                        dcTitle =                         {
                            def =                             (
                                "Het melkmeisje ()",
                                "De melkmeid (voormalige titel)"
                            );
                        };
                        dcType =                         {
                            def =                             (
                                schilderij
                            );
                        };
                        dctermsCreated =                         {
                            def =                             (
                                "ca. 1660 - ca. 1660"
                            );
                        };
                        dctermsExtent =                         {
                            def =                             (
                                "hoogte 45.5 cm",
                                "breedte 41 cm"
                            );
                        };
                        dctermsMedium =                         {
                            def =                             (
                                doek,
                                olieverf
                            );
                        };
                        edmType = IMAGE;
                        europeanaProxy = 0;
                        proxyFor = "/item/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                        proxyIn =                         (
                            "/aggregation/provider/90402/18B27E0B0BE485841E31A57093650D3431F36444"
                        );
                    },
                                        {
                        about = "/proxy/europeana/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                        europeanaProxy = 1;
                        proxyFor = "/item/90402/18B27E0B0BE485841E31A57093650D3431F36444";
                        proxyIn =                         (
                            "/aggregation/europeana/90402/18B27E0B0BE485841E31A57093650D3431F36444"
                        );
                        year =                         {
                            def =                             (
                                1660,
                                "http://semium.org/time/1660"
                            );
                        };
                    }
                );
                timespans =                 (
                                        {
                        about = "http://semium.org/time/16xx_3_quarter";
                        prefLabel =                         {
                            en =                             (
                                "3 quarter of the 17th century"
                            );
                            fr =                             (
                                "3e quart 17e si\U00e8cle"
                            );
                            ru =                             (
                                "3-\U044f \U0447\U0435\U0442\U0432\U0435\U0440\U0442\U044c 17-\U0433\U043e \U0432\U0435\U043a\U0430"
                            );
                        };
                    },
                                        {
                        about = "http://semium.org/time/1660";
                        isPartOf =                         {
                            en =                             (
                                "http://semium.org/time/16xx_3_quarter"
                            );
                        };
                        prefLabel =                         {
                            def =                             (
                                1660
                            );
                        };
                    }
                );
                title =                 (
                    "Het melkmeisje ()",
                    "De melkmeid (voormalige titel)"
                );
                type = IMAGE;
                year =                 (
                    1660
                );
            };
            requestNumber = 0;
            statsDuration = 19;
            success = 1;
        };
    };
    status = 0;
    "status_msg" = searched;
}

</pre>

Mapping of the pages to the data

![](images/screenshots and data explanation - the side filter.jpg)
![](images/screenshots and data explanation - the item page - connect buttons.jpg)
![](images/screenshots and data explanation - the item page - facebook fields.jpg)
![](images/screenshots and data explanation - the item page - features searches.jpg)
![](images/screenshots and data explanation - the item page - main display items.jpg)
![](images/screenshots and data explanation - the item page - meta and links.jpg)
![](images/screenshots and data explanation - the item page - twitter fields.jpg)
![](images/screenshots and data explanation - the results display.jpg)
![](images/screenshots and data explanation - the side filter.jpg)
