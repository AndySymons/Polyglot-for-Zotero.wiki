## General 

The plugin is to be built to be compliant with all Zotero 9 standards and conventions. 

There are two parts to the plugin
1. A Panel in the Zotero UI where the user enters the translations
1. A background Style Bridge to map original field and the translations onto the standard CSL variables 

The connection between the two is the custom tags in the Zotero 'Extra' field. 

## The Polyglot for Zotero UI Panel 

When the _Polyglot for Zotero_ plugin is active, the Polyglot icon is added to the right side of the window with other Zotero and plugin facilities. Clicking that icon will scroll the pane to the left of it to the Polyglot section (in case it was not already visible). 

The Polyglot pane has  
- a fields list 
- a formatting options menu  


### Fields list  
- Lists all the fields valid for the item type of the selected item that are translatable 
- Uses the same language as the Zotero UI, as defined in Zotero preferences, so the Polyglot list will match the Zotero Info list
- Non-translatable fields are numbers, dates, and fields with a fixed format: DOI, URL, ISBN etc. These are not included in the polyglot pane 
- Clicking on an item in list opens two text fields
    - a short one for the language code (two letters)
    - a longer one for the translated text 

### PGL tag format 

In common with other plugins, _Polyglot_ uses the Zotero 'Extra' field to pass information between the two parts. 
Polyglot tags (the key in the key-value pair) have three parts 
    - Prefix: `pgl-`: To avoid clashes with Zotero (now or in the future), or with other plugins such as CNE, all _Polyglot_ tags have the unique prefix `pgl-`.
    - Body: The standard Zotero name of the field translated, e.g. `title`, `publisher`, `place`.
        - Any _text_ field can be translated, but of course number fields (like Page), date-time fields (like Accessed), and fields with specific formats, such as URL and ISBN, are not subject to translation.   
    - Suffix: The translation language as a standard ISO two-letter code, e.g. `-en` (English), `-de` (German), `-es` (Spanish), `-nl` (Dutch)     

- Example PGL tags:  
    - Example 1, for a book called _Der Tod im Werk von Joseph Beuys_
        - `pgl-title-en: Death in the Work of Joseph Beuys`
        - `pgl-title-pt: A morte na obra de Joseph Beuys`
        - `pgl-title-fr: La mort dans l'œuvre de Joseph Beuys`
    - Example 2, for a paper in a German archive called ZADIK (Zentralarchiv für deutsche und internationale Kunstmarktforschung)
        - `pgl-archive-en: Central Archive for German and International Art Market Research`
        - `pgl-archive-nl: Centraal archief voor Duits en internationaal kunstmarktonderzoek`
        - `pgl-archive-es: Archivo Central para la Investigación del Mercado del Arte Alemán e Internacional`
- Capitalisation: I recommend you use the norm for the language in question (as in the examples); but note that some styles might change this to the norm for the target language. Unfortunately, there is not much I can do about that :-( 

Language selection is from a short dropdown list of favourite languages that is defined in the plugin preferences.

## The Style Bridge 

When a citation is generated the Polyglot Style Bridge is invoked for each CLS variable to  
1. Take the original Zotero field value 
2. Find and PGL tags in Extra that correspond to the target language that is selected in Zotero styles selection pane or target Document variables.
3. If there is one
    a. put it between formatting symbols if required (see below) 
    b. put it between square brackets (common to all citation styles for editorial/author interventions) 
    c. append it to the original Zotero field value 
4. Pass the result onto the relevant CSL field.  

## The formatting options menu  
To avoid style hacks, _Polyglot for Zotero_ offers the user a simple direct choice.
    - Format the translation to match the style of the original field (Recommended for APA).
        - Example (Book title): _Original [Translation]_
    - Force translation text to be unitalicised, even when the main field is italicised (Recommended for MHRA, Chicago, MLA, etc.).
        - Example (Book title): _Original_ [Translation]

# Acceptance testing

I will test in stages (provisional list) 

1. It can be installed 
1. It displays a UI panel in a clear format and the same language as Zotero 
2. The UI panel correctly lists all translatable fields applicable to the current item type
1. The UI uses the correct UI language (so matches the Info pane) 
3. The shortlist of languages can be defined in preferences 
3. The shortlist of languages is correctly used in the field list   
1. Entries in the Polyglot panel convert correctly to 'Extra' tags
1. I can create multilingual citations 
    1. in any CSL style 
    1. with any combination of source document language, Zotero UI language and target document language. 
