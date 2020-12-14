# Resolution Editor

## About

The ResolutionEditor (Resa) is one of the main components of MUNity. It allows to write, read and interact with Resolution-Documents.

## General Resolution Structure

A Resolution consists of a Header, Preamble and OperativeSection. 


![ExampleStructure](https://i.imgur.com/Iultg4F.png)

### Header
The Header contains the main informations of the document for example the Topic, AgendaItem, Session, DocumentName, Committee, Submitter and Supporters.

### Preamble
The Preamble contains a list of Preamble Paragraphs.

### Operative Section
The OperativeSection contains a list of Operative Paragraphs and the Amendments for this paragraph.

#### Operative Paragraph

An Operative Paragraph consists of the Text, it can have a list of sub paragraphs, a list of comments (Notices). You can give a paragraph a custom name.

#### Virtual Paragraph
A virtual Paragraph is any kind of paragraph that is not in the resolution may come because there is an Amendment hanging on it. The two types of amendments that could do that are the amendment to move a paragraph and the amendment to add a new paragraph.
