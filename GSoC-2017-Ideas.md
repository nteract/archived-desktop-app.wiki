# Project Ideas
## Important Note:
This list is not exhaustive, if you have an idea for a project not listed here, tell us! We can work with you to create a proposal.

## Improved Completion

Summary: We want Jupyter frontends (notebooks, IDE plugins, etc.) to have richer autocomplete information.

This work will span three projects:

* IPython or another well supported kernel like Julia, R, node.js, or Scala
* A frontend (nteract notebook and/or Hydrogen)
* `jupyter_client` - updates to the spec

### Motivation

With introspection in the kernels, we can create completions that are even more informative than the best static analysis tools in compiled languages. `autocomplete-plus` in Atom with Facebook's ObjectiveC tools provides a good bar:

![autocomplete-plus ObjC completion](https://cloud.githubusercontent.com/assets/69169/6793516/b5063a66-d182-11e4-8da4-41a66da4e0c7.png)

These tools are important because they allow our users to see and understand exactly what is going on without guesswork. Instead of requiring the user write some text and ask for an action to be performed on it, the interface should surface information when it is relevant. The user should never have to take an action blind or search for the information they need. 

As an example, this is an experimental prototype using Hydrogen and IJulia:

<img width="379" alt="screenshot 2015-07-13 17 49 00" src="https://cloud.githubusercontent.com/assets/597829/8679580/6e2d976a-2a29-11e5-8019-8e124f16e372.png">
<img width="237" alt="screenshot 2015-07-13 17 55 15" src="https://cloud.githubusercontent.com/assets/597829/8679588/75e32efc-2a29-11e5-8a6d-c583382ada4a.png">
<img width="403" alt="screenshot 2015-07-13 17 56 07" src="https://cloud.githubusercontent.com/assets/597829/8679592/796efa7e-2a29-11e5-835b-3800126abf64.png">

Note the live values in the right column of the variable completions.

This work has been started in the past in [jupyter/jupyter_client#51](https://github.com/jupyter/jupyter_client/issues/51).

## Sidecar

Bring in the nteract React components to rebuild [sidecar](https://github.com/nteract/sidecar).

## WCAG Accessibility for nteract

nteract was created with the mission statement:
>The nteract organization explores what is possible (and impossible) in interactive computing experiences. We investigate cutting edge technology to build small components that others can combine to create the next big thing. nteract is all about learning together and learning from each other.


From the Web Accessibility initiative website: 
>The Web Content Accessibility Guidelines (WCAG) documents explain how to make web content more accessible to people with disabilities. Web "content" generally refers to the information in a web page or web application, including:

- natural information such as text, images, and sounds
- code or markup that defines structure, presentation, etc.

Currently, nteract does not satisfy all the standards set by WCAG 2.0. This means that potential users who use tools including but not limited to screen-readers, magnifying tools, dictation devices and more are left unable to interact with nteract reliably, in conflict with our mission statement.

In order to satisfy the WCAG standards, nteract is looking for a student to go through the criteria set by the WCAG website and create a project proposal to enhance nteract's accessibility. This proposal should focus on iteratively making fixes towards an eventual conformance to the four criterion outlined in the [quick reference](https://www.w3.org/WAI/WCAG20/quickref/).

In order to be deemed accessible, nteract must be:
- Perceivable
- Operable
- Understandable
- Robust 

Absolute mastery and/or comprehensive knowledge of the WCAG standard is not expected from the proposal. A proposal for this project should contain a nearly complete checklist of nteract's features to be tested and a clear demonstration of the WCAG details that must be holistically understood during the Summer coding period. 

In addition to a written proposal, an applicant must create a realistic and thorough timeline for how accessibility-related shortcomings will be discovered and their corresponding fixes will be made. The timeline should  contain a realistic amount of time allotted for research into the small details of the various accessibility criteria, weekly blogging about work and research being done, and actual coding. This may also involve time dedicated to learning react, electron, and details of the Jupyter notebook.

