# How to Create a Test Case

This page is to walk you through the things you have to do to make a test case.  WE assume that you have a DMN model, and that model is available in XML form.  While the model may be very big and complex, there are only a few things you need to know to make a test.   Below is a DMN model for example:

    <?xml version="1.0" encoding="UTF-8"?>
    <definitions id="_0001-input-data-string" name="0001-input-data-string"
        namespace="https://github.com/agilepro/dmn-tck"
        xmlns="http://www.omg.org/spec/DMN/20151101/dmn.xsd"
        xmlns:feel="http://www.omg.org/spec/FEEL/20140401">
        <decision name="Greeting Message" id="d_GreetingMessage">
            <variable name="Greeting Message" typeRef="feel:string"/>
            <informationRequirement>
                <requiredInput href="#i_FullName"/>
            </informationRequirement>
            <literalExpression>
                <text>"Hello " + Full Name</text>
            </literalExpression>
        </decision>
        <inputData name="Full Name" id="i_FullName">
            <variable name="Full Name" typeRef="feel:string"/>
        </inputData>
    </definitions>

This is a very simple DMN with a single input and a single output.  The input is named "Full Name" and the output is named "Greeting Message".  The entire thing is saved in a file called "0001-input-data-string.dmn".  

## Form of the Test Case

Below is a template of a test case with tokens in the places to be filled in.

    <?xml version="1.0" encoding="UTF-8"?>
    <testCases xmlns="http://www.omg.org/spec/DMN/20160719/testcase" 
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xmlns:xs="http://www.w3.org/2001/XMLSchema">
        <modelName>{1}</modelName>
        <labels>
            <label>{2}</label>
            <label>{2}</label>
        </labels>
        <testCase id="{3}">
            <description>{4}</description>
            <inputNode name="{5}">
                <value xsi:type="{9}">{6}</value>
            </inputNode>
            <resultNode name="{7}" type="decision">
                <expected>
                    <value>{8}</value>
                </expected>
            </resultNode>
        </testCase>
    </testCases>

## Naming

Generally tests will employ names that repeat each other.  This is not required.  The test case file specifies any number of separate test cases.  The entire set of tests might be called a test set.  Pick a good name for the test set.  This name starts with a unique test set number (to simply references to it) and then some explanation text using hyphens between the words.  In this example, the test set is named "0001-input-data-string".   

Create a folder with the name of the test set:  "0001-input-data-string".   

Usually the test file has a name of the test set with "-test-01-xml" at the end.   Thus for this case we might name the file "0001-input-data-string-test-01-xml"

The DMN file also by convention has the same name as the test set as well.  Thus the DMN file would be named "0001-input-data-string.dmn"  It is not required to have this name, because the test file actually specifies the exact name of the MDN file, but it is just the most common convention.

You might have some other files in the folder, but these are expected to be supporting documentation.  Often a PDF files is included that shows the DMN diagram, but that is not required.  These are ignored as far as the testing is concerned.

## 1 - the dmn model name

In the spot marked `{1}` above, put the entire name of the DMN file, exactly as it appears in the folder.

## 2- labels

You can specify as many labels as you want.  Please check with the [Glossary](https://dmn-tck.github.io/tck/glossary.html) to get suggestions for the labels to use.  The labels are used to group certain results together, and to help people to find tests that they might be interested in, but they don't effect the running of the tests in any way.  

## 3 - texst case id

Within the test file, each test case must have a unique ID