Inherit from PAPIView
implement Interface IPAPIView

Needs:
  CTOR() { InitializeComponent(); }

public override void SetTextToActiveLanguage(){...}

Views are called with Open(PAPIView caller);
Popups are called with Popup(PAPIView parent);