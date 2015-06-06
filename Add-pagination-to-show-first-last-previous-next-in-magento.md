**How can I change pagination to show first last previous next**


Magento already shows previous and next images if needed.  
So in order to add first and last links modify `app/design/fronend/{package}/{theme}/template/page/html/pager.phtml` and add this inside the `<?php if (!$this->isFirstPage()): ?>` statement.

  `  <li>`
        `<a class="first" href="<?php echo $this->getFirstPageUrl() ?>" title="<?php echo $this->__('first') ?>">`
    `</li>`

and inside the `<?php if (!$this->isLastPage()): ?>` add this:

`    <li>`
        `<a class="first" href="<?php echo $this->getLastPageUrl() ?>" title="<?php echo $this->__('last') ?>">`
    `</li>`

