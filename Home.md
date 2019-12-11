Welcome to the Projekt_dsd_gui wiki!

kopier:

def SingleBrowse(self):
        # browsing for a folder and changing it to a string
        filePath = QtWidgets.QFileDialog.getExistingDirectory(self, 'Select a folder:', "-/Desktop/",
                                                              QtWidgets.QFileDialog.ShowDirsOnly)
        filePath = str(filePath)
        # Adding variables for the various lists
        ActionFilePath = filePath + "/actions/"
        DecisionFilePath = filePath + "/decisions/"
        DecisionList = self.findChild(QtWidgets.QListWidget, 'DecisionList')
        ActionList = self.findChild(QtWidgets.QListWidget, 'ActionList')
        DSDList = self.findChild(QtWidgets.QListWidget, 'DSDList')
        DecisionList.setDragEnabled(True)
        DSDList.setAcceptDrops(True)
        ActionList.setDragEnabled(True)
        DeleteAllButton = self.findChild(QtWidgets.QPushButton, 'DeleteAllButton')
        SingleDelete = self.findChild(QtWidgets.QPushButton, 'SingleDeleteButton')
        SingleDelete.setEnabled(True)
        DeleteAllButton.setEnabled(True)
        SaveButton = self.findChild(QtWidgets.QPushButton, 'SaveButton')
        SaveButton.setEnabled(True)
        SaveButton.clicked.connect(self.SaveButtonClick)
        EditButton = self.findChild(QtWidgets.QPushButton, 'EditButton')
        EditButton.setEnabled(True)
        SortButton = self.findChild(QtWidgets.QPushButton, 'SortButton')
        SortButton.setEnabled(True)
        DSDList.clear()
        DecisionList.clear()
        ActionList.clear()