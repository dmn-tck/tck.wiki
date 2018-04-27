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