Instruction block:
```
<a target="_blank" href="#" id="jhpLink">Click me</a>
<script type="text/javascript">
function JHPFindCaseId(){
  for(var els = document.getElementsByClassName('dropdown clearfix'), i = els.length; i--;){
    for(var child = els[i].firstChild; child != null; child = child.nextSibling){
      if (child.tagName == 'LI'){
        for(var grandchild = child.firstChild; grandchild != null; grandchild = grandchild.nextSibling){
          if (grandchild.tagName == 'H2'){
            if (grandchild.innerHTML && grandchild.innerHTML.substring(0, 7) == "Case No"){
              var regExp = /\(([^)]+)\)/;
              var matches = regExp.exec(grandchild.innerHTML);
              if (matches[1]){
                return(matches[1]);
              }
            }
          }
        }
      }
    }
  }
}

function myOnLoad(event){
  var theValues = jQuery("form.formtable").first().serializeArray();
  jQuery(".form_element_static_value").each(function(){
    theValues.push({'name': jQuery('label[for="' + jQuery(this).attr('id') + '"]').html(), 'value': jQuery(this).html()});
  });
  theValues.push({'name': 'identification_number', 'value': JHPFindCaseId()});
  jQuery("#jhpLink").attr("href", "https://demo.docassemble.org/?i=playground1%3Alstest.yml&args=" + btoa(JSON.stringify(theValues)));
}

if(window.attachEvent) {
    window.attachEvent('onload', myOnLoad);
} else {
    if(window.onload) {
        var curronload = window.onload;
        var newonload = function(evt) {
            curronload(evt);
            myOnLoad(evt);
        };
        window.onload = newonload;
    } else {
        window.onload = myOnLoad;
    }
}
</script>
```

Interview:
```
metadata:
  title: Legal Server Test
  short title: LS Test
---
modules:
  - docassemble.base.legal
---
objects:
  - client: Individual
---
include:
  - signature-questions.yml
---
mandatory: true
code: |
  multi_user = True
  user = client
  role = 'client'
---
initial: true
code: |
  update_info(user, role, current_info)
---
code: |
  welcome_screen_shown = True
  force_ask(welcome_screen)
---
sets: welcome_screen
question: |
  Welcome, ${ arguments['matter:first'] } ${ arguments['matter:last'] }
subquestion: |
  Press Continue, or resume this interview on your mobile device by
  taking a picture of this QR code.
  
  ${ interview_url_as_qr() }
buttons:
  - Continue: continue
---
code: |
  ls_args = from_b64_json(url_args.get('args', None))
  if ls_args is not None:
      arguments = dict()
      for arg in ls_args:
          arguments[arg['name']] = arg['value']
---
code: |
  client.name.first = arguments['matter:first']
  client.name.last = arguments['matter:last']
  client.ssn = arguments['matter:ssn']
  client.phone = arguments['matter:phone_home']
  organization = "Philadelphia Legal Assistance"
---
sets: all_done
question: |
  All done
subquestion: |
  Your signed agreement is below.
attachments:
  - name: "Agreement with ${ organization }"
    filename: agreement
    valid formats:
      - pdf
    metadata:
      SingleSpacing: true
    content: |
      [BOLDCENTER] Agreement between ${ user } and ${ organization }
      
      I, ${ client }, promise to be good.
      
      ${ client.signature.show(width='2in') }
      
      | Date: ${ today() }
      | SSN: ${ client.ssn }
      | Phone number: ${ client.phone }
---
yesno: client_agrees_to_sign
question: |
  Do you agree to be good?
---
sets: client_told_goodbye
question: Goodbye
subquestion: |
  We are sad that you have not agreed to be good.
buttons:
  - Exit: exit
---
mandatory: true
code: |
  need(welcome_screen_shown)
  if not client_agrees_to_sign:
    need(client_told_goodbye)
  need(all_done)
```