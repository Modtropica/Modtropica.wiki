## a list of some error code in poptropica
# Note: this list may be incomplete
***
# Error #1009 <br/>
something in the code crashed like trying to load scene that have broken code<br/>
 - TypeError: Error #1009<br/>
         - at game.scenes.photoBoothIsland.photoBoothScene::PhotoBoothScene/loaded()<br/>
         - at game.scene.template::GameScene/allItemsLoaded()<br/>
         - at game.scene.template::ItemGroup/addItems()<br/>
         - at game.scene.template::ItemGroup/setupScene()<br/>
         - at game.scene.template::GameScene/addItems()<br/>
         - at game.scene.template::GameScene/addGroups()<br/>
         - at org.osflash.signals::Slot/execute()<br/>
         - at org.osflash.signals::OnceSignal/dispatch()<br/>
         - at game.managers::SceneDataManager/sceneFilesLoaded()<br/>
         - at game.managers::SceneDataManager/loadSceneFiles()<br/>
         - at game.managers::SceneDataManager/parseSceneData()<br/>
         - at engine.managers::FileManager/fileLoaded()<br/>
         - at org.osflash.signals::Slot/execute()<br/>
         - at org.osflash.signals::OnceSignal/dispatch()<br/>
         - at org.assetloader.signals::LoaderSignal/dispatch()<br/>
         - at org.assetloader.loaders::BaseLoader/complete_handler()<br/>
         - at org.assetloader.loaders::TextLoader/complete_handler()<br/>
***
