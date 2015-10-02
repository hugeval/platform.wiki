Use context attribute:
```
columns:
            originalFilename:
                type: twig
                label: oro.attachment.file.filename.label
                frontend_type: html
                template: OroAttachmentBundle:Attachment:Datagrid/Property/allachmentLink.html.twig
                context:
                   my_custom_var: 'my_string_constant'
                   my_other_var: @some_service->getData
```